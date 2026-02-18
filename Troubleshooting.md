## Agent Freezes Completely Mid-Task

**Symptom:** The agent stops producing output entirely — no error, no progress, just silence for minutes at a time. Often happens partway through `npm install`, a `cargo build`, running tests, or any operation that writes a lot of temporary data.

**Cause:** `/tmp` inside the container is full. `/tmp` is a **tmpfs** — a RAM-backed filesystem with a hard size cap. When it fills up the kernel returns `ENOSPC` to every process that tries to write. Most build tools (npm, cargo, pytest, TypeScript compilers, Docker) are not written to handle this gracefully — they freeze waiting for a write that will never succeed.

Common sources of large `/tmp` usage:
- `npm` / `yarn` / `pnpm` — package tarballs and unpack staging
- `cargo` — incremental compilation artefacts and linker inputs
- Test runners — coverage reports, snapshots, JUnit XML output
- `tsc` / Babel — intermediate `.js` files and source maps
- Docker builds — layer staging and build context tarballs
- `sort`, `grep`, `awk` on large datasets — write temp files to `/tmp` by default

**Why Linux doesn't auto-clean it:** Ubuntu's `systemd-tmpfiles-clean.timer` runs daily and only removes files older than 10 days. Nothing in a normal session ever ages out. There is no back-pressure mechanism — the kernel does not evict files when space runs low the way it pages out memory.

**Diagnosis:** From your host while the agent is running:

```bash
# Check how full /tmp is
incus exec <container-name> -- df -h /tmp

# Find the largest files/directories
incus exec <container-name> -- du -sh /tmp/* 2>/dev/null | sort -rh | head -20
```

**Immediate fix (without restarting):** Clear known large cache directories:

```bash
incus exec <container-name> -- find /tmp -maxdepth 1 -name 'npm-*' -exec rm -rf {} +
incus exec <container-name> -- find /tmp -maxdepth 1 -size +100M -delete
```

**Permanent fix:** Increase the `/tmp` size cap in your config (takes effect on next session start):

```toml
# ~/.config/coi/config.toml  or  .coi.toml in your project
[limits.disk]
tmpfs_size = "8GiB"   # default is 4GiB
```

**Alternative:** Move `TMPDIR` onto disk instead of the RAM-backed tmpfs, avoiding the size limit entirely at the cost of slightly slower temp I/O:

```bash
# Add to your project's .claude.json or run at the start of the session
export TMPDIR=/workspace/.tmp
mkdir -p "$TMPDIR"
```

Note: `/workspace/.tmp` is on your host filesystem, so files persist after the session — add it to `.gitignore` and clean it up periodically.

**COI's built-in protection (since v0.7.0):**
- `/tmp` defaults to the container's root virtual disk — no RAM cap, shares the storage pool
- `/etc/tmpfiles.d/coi-tmp-cleanup.conf` in the base image removes files not accessed for 1 hour
- `systemd-tmpfiles-clean.timer` overridden to run every 15 minutes so abandoned artefacts are reclaimed automatically
- Optional RAM-backed tmpfs available by setting `tmpfs_size = "4GiB"` in `[limits.disk]`

---

## DNS Issues During Build

**Symptom:** `coi build` hangs at "Still waiting for network..." even though the container has an IP address.

**Cause:** On Ubuntu systems with systemd-resolved, containers may receive `127.0.0.53` as their DNS server via DHCP. This is the host's stub resolver which only works on the host, not inside containers.

**Automatic Fix:** COI automatically detects and fixes this issue during build by:
1. Detecting if DNS resolution fails but IP connectivity works
2. Injecting public DNS servers (8.8.8.8, 8.8.4.4, 1.1.1.1) into the container
3. The resulting image uses static DNS configuration

**Permanent Fix:** Configure your Incus network to provide proper DNS to containers:

```bash
# Option 1: Enable managed DNS (recommended)
incus network set incusbr0 dns.mode managed

# Option 2: Use public DNS servers
incus network set incusbr0 raw.dnsmasq "dhcp-option=6,8.8.8.8,8.8.4.4"
```

After applying either fix, future containers will have working DNS automatically.

**Note:** The automatic fix only affects the built image. Other Incus containers on your system may still experience DNS issues until you apply the permanent fix.

**Why doesn't COI automatically run `incus network set` for me?**

COI deliberately uses an in-container fix rather than modifying your Incus network configuration:

1. **System-level impact** - Changing Incus network settings affects all containers on that bridge, not just COI containers
2. **Network name varies** - The bridge might not be named `incusbr0` on all systems
3. **Permissions** - Users running `coi build` might not have permission to modify Incus network settings
4. **Intentional configurations** - Some users have custom DNS configurations for their other containers
5. **Principle of least surprise** - Modifying system-level Incus config without explicit consent could break other setups

The in-container approach is self-contained and only affects COI images, leaving your Incus configuration untouched.
