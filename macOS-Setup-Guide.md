# macOS Setup Guide

COI can run on macOS by using Incus inside a [Colima](https://github.com/abiosoft/colima) or [Lima](https://github.com/lima-vm/lima) VM. These tools provide Linux VMs on macOS that can run Incus.

**Automatic Environment Detection**: COI automatically detects when running inside a Colima or Lima VM and adjusts its configuration accordingly. No manual configuration needed — including when your Mac user's UID isn't 1000 (accurate as of v0.10.0).

## How It Works

1. **Colima/Lima handle UID mapping** - These VMs mount macOS directories using virtiofs and map UIDs at the VM level
2. **COI detects the environment** - Checks for virtiofs mounts in `/proc/mounts` and the `lima` user
3. **UID shifting is auto-disabled** - COI automatically disables Incus's `shift=true` option to avoid conflicts with VM-level mapping
4. **Mismatched UIDs are remapped automatically** - When the VM-side user's UID differs from the container's `code` user (e.g. your Mac's primary user is UID 501), COI applies a `raw.idmap` mapping at container creation, before first boot — so workspace files stay writable on both sides with no config

> **Note:** If you added the old `[incus] code_uid = <your uid>` workaround from before v0.10.0, you can remove it — the `raw.idmap` handling made it unnecessary.
>
> This environment shape is continuously verified in CI: every PR runs a **lima-smoke** lane (COI inside a Lima VM, virtiofs mount, non-1000 guest UID).

## Network Mode on macOS

Network isolation modes (`restricted`, `allowlist`) work inside Colima/Lima/OrbStack VMs (accurate as of v0.10.0): they are enforced with **nftables**, and `nft` is a standard Incus dependency on common VM images — no extra setup. Verified on an OrbStack Ubuntu 24.04 VM with Incus from the Zabbly repo: `restricted` mode blocks private networks while still allowing internet out.

> Older versions of this guide said these modes require firewalld and recommended `mode = "open"` — that predates COI's migration to nftables and is no longer true. Prefer keeping `restricted` (the safer default) unless it demonstrably fails on your image.

To confirm enforcement works on your VM image (kernel netfilter modules can vary by base image):

```bash
coi health   # the "Network restriction" check must pass
```

If — and only if — that check fails on your image, fall back to open mode:

```toml
# ~/.coi/config.toml
[network]
mode = "open"
```

## AWS Bedrock on macOS/Colima

If you're using Claude via AWS Bedrock, COI will automatically validate your setup when running in Colima/Lima and prevent startup with helpful error messages if anything is misconfigured.

### Common Issues and Fixes

**Issue 1: Dual .aws Directory Locations**

Colima creates two `.aws` locations that can get out of sync:
- `/home/lima/.aws/` - Lima's VM home (where `~` expands inside Colima)
- `/Users/<yourname>/.aws/` - macOS home (mounted via virtiofs)

**Solution:** Pick one location and be consistent:
1. **Recommended:** Use macOS path `/Users/<yourname>/.aws/`
2. Run `aws sso login` on your Mac (not inside Colima)
3. Ensure it's mounted to containers (see below)

**Issue 2: Restrictive Permissions on SSO Cache**

AWS SSO creates cache files with permissions `-rw-------` (600), which become unreadable inside containers.

**Solution:** After running `aws sso login`, fix permissions:
```bash
chmod 644 ~/.aws/sso/cache/*.json
```

**Issue 3: .aws Not Mounted**

The container needs access to your AWS credentials.

**Solution:** Add to your config:
```toml
# ~/.coi/config.toml
[[mounts.default]]
host = "~/.aws"
container = "/home/code/.aws"
```

### Complete Bedrock Setup Example

1. Configure Bedrock in `~/.claude/settings.json`:
```json
{
  "anthropic": {
    "apiProvider": "bedrock",
    "bedrock": {
      "region": "us-west-2",
      "profile": "default"
    }
  }
}
```

2. Set up AWS SSO (on macOS, not in Colima):
```bash
aws configure sso
aws sso login
chmod 644 ~/.aws/sso/cache/*.json
```

3. Configure mount in `~/.coi/config.toml`:
```toml
[[mounts.default]]
host = "/Users/<yourname>/.aws"
container = "/home/code/.aws"
```

4. Launch COI:
```bash
colima ssh
coi shell
```

COI will validate your setup and provide clear error messages if anything is missing or misconfigured.

## Setup Instructions

> **Note: Ubuntu Template Assumed**
> The commands below use `apt` and assume the default Colima/Lima Ubuntu template. If you started Colima with a different distro (e.g., `colima start --image debian`), substitute your distro's package manager. The Ubuntu template is recommended for COI — it is the most tested and matches the base image COI builds on.

```bash
# Install Colima (example)
brew install colima

# Start Colima with the Ubuntu template (default) and sufficient resources
colima start --cpu 4 --memory 8 --disk 50

# SSH into the VM
colima ssh

# Inside the VM, install Incus
sudo apt update && sudo apt install -y incus
sudo incus admin init --auto
sudo usermod -aG incus-admin $USER
newgrp incus-admin

# Install COI
curl -fsSL https://raw.githubusercontent.com/mensfeld/code-on-incus/master/install.sh | bash

# Build image and start a session
coi build
coi shell
```

## Manual Override

In rare cases where auto-detection doesn't work, you can manually configure:

```toml
# ~/.coi/config.toml
[incus]
disable_shift = true
```

---

## See Also

- [Linux Setup Guide](Linux-Setup-Guide) - Linux-specific installation
- [Configuration](Configuration) - Post-install configuration reference
- [Network Isolation](Network-Isolation) - Network mode limitations on macOS
