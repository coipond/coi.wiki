## Configuration Files

COI uses TOML configuration files. The primary user config lives at:

```
~/.coi/config.toml
```

Create this file manually — no generator command is needed. See the [Full Config Reference](#full-config-reference) below for a complete example you can copy and trim down.

## Configuration Hierarchy

Settings are loaded in order, with later sources overriding earlier ones:

| Priority | Source | Path |
|----------|--------|------|
| 1 (lowest) | Built-in defaults | embedded `profiles/default/config.toml` |
| 2 | User config | `~/.coi/config.toml` |
| 3 | Project config | `./.coi/config.toml` (repo root) |
| 4 | `COI_CONFIG` env var | Path to a custom config file |
| 5 | Environment variables | `CLAUDE_ON_INCUS_*`, `COI_*` |
| 6 (highest) | Operational CLI flags | `--workspace`, `--slot`, `--persistent`, `--resume`, `--profile`, `--image` |

Each layer only overrides the fields it explicitly sets. Unset fields inherit from the previous layer.

## Per-Repository Configuration

Place a `.coi/config.toml` file in any repository root to auto-configure COI for that project. When you run `coi shell` from that directory, the project config is automatically loaded.

**Key points:**
- Only the fields you set are overridden — everything else inherits from your user and system defaults
- The file uses the same TOML format and sections as the user config
- The `.coi/` directory can also contain build scripts, profile directories, and other project assets
- Useful for teams: commit `.coi/` to the repo so every developer gets the same container image, environment, and resource limits without touching their personal config

> **Migration from 0.7.x:** Project config has moved from `.coi.toml` to `.coi/config.toml`. COI will refuse to start if a `.coi.toml` file is detected, displaying the migration command: `mkdir -p .coi && mv .coi.toml .coi/config.toml`.

### Example `.coi/config.toml`

```toml
# my-project/.coi/config.toml — project-specific overrides

[container]
image = "coi-rust"
persistent = true
# alias = "my-rust-project"
# storage_pool = ""

[defaults]
forward_env = ["CARGO_REGISTRY_TOKEN"]

[defaults.environment]
RUST_BACKTRACE = "1"

[tool]
name = "claude"
permission_mode = "bypass"

[tool.claude]
effort_level = "high"

[limits.cpu]
count = "4"

[limits.memory]
limit = "4GiB"

[limits.runtime]
max_duration = "4h"
```

With this file in your repo root and a user config that sets `code_uid = 1000` and `group = "incus-admin"`, those user settings still apply — only `image`, `persistent`, `forward_env`, `environment`, and `limits` are overridden by the project config.

### What you can set in `.coi/config.toml`

Any section from the full config is valid in a project config:

| Section | Example use case |
|---------|-----------------|
| `[container]` | Image, persistence, alias, storage pool |
| `[defaults]` | Model, environment variables, `forward_env` |
| `[limits.*]` | CPU, memory, disk, and runtime limits |
| `[tool]` | Default AI tool, permission mode, context file |
| `[network]` | Network isolation mode and allowed domains |
| `[mounts]` | Additional mount points |
| `[git]` | Git hooks write access |
| `[ssh]` | SSH agent forwarding |
| `[timezone]` | Container timezone (host, fixed, or UTC) |
| `[security]` | Protected path overrides |
| `[monitoring]` | Security monitoring settings |
| `profiles/` | Named configuration profiles (as [profile directories](Profiles)) |

## Full Config Reference

```toml
[container]
image = "coi-default"
persistent = false
storage_pool = ""              # empty = Incus default pool
# alias = "myproject"          # Human-friendly name for this workspace's containers

[container.build]
# base = "coi-default"
# script = "build.sh"

[defaults]
model = "claude-sonnet-4-5"
# Forward host environment variables into the container by name
# Values are read from the host at session start — never stored in config
# forward_env = ["ANTHROPIC_API_KEY", "GITHUB_TOKEN"]
# Static environment variables set inside the container
# [defaults.environment]
# MY_VAR = "value"

[tool]
name = "claude"              # AI coding tool: "claude", "opencode"
permission_mode = "bypass"   # "bypass" (default) or "interactive"
# binary = "claude"          # Optional: override binary name
# Path to a custom context file injected as ~/SANDBOX_CONTEXT.md in every container.
# Supports ~ expansion. If empty, the built-in template is used.
# context_file = "~/my-sandbox-context.md"
# Auto-inject sandbox context into tool's native context system (default: true)
# Claude: writes to ~/.claude/CLAUDE.md; OpenCode: sets instructions field in opencode.json
# auto_context = true

# Claude-specific settings
[tool.claude]
effort_level = "medium"      # "low", "medium", or "high"

[paths]
sessions_dir = "~/.coi/sessions"
storage_dir = "~/.coi/storage"
logs_dir = "~/.coi/logs"
# preserve_workspace_path = true  # Mount at same path as host instead of /workspace

[incus]
project = "default"
group = "incus-admin"
code_uid = 1000
code_user = "code"
# disable_shift = false      # Disable UID shifting (for Colima/Lima environments)

[ssh]
forward_agent = false  # Forward host SSH agent (keys stay on host)

[network]
# mode = "restricted"        # "restricted" (default), "open", or "allowlist"
# block_private_networks = true
# block_metadata_endpoint = true
# allowed_domains = ["github.com", "pypi.org"]       # Only used in "allowlist" mode
# refresh_interval_minutes = 30                       # Max DNS refresh interval (actual uses DNS TTL if shorter)
# allow_local_network_access = false                  # Allow connections from entire local network

[network.logging]
# enabled = true                   # Network logging enabled by default
# path = "~/.coi/logs/network.log" # Default log path

[mounts]
# Default mounts applied to all sessions
# [[mounts.default]]
# host = "~/.aws"
# container = "/home/code/.aws"
# readonly = false              # Set to true for read-only mount

[limits.cpu]
count = ""           # "2", "0-3", "0,1,3" or "" for unlimited
allowance = ""       # "50%", "25ms/100ms" or "" for unlimited
priority = 0         # 0-10

[limits.memory]
limit = ""           # "512MiB", "2GiB", "50%" or "" for unlimited
enforce = "soft"     # "hard" or "soft"
swap = "true"        # "true", "false", or size like "1GiB"

[limits.disk]
read = ""            # "10MiB/s", "1000iops" or "" for unlimited
write = ""           # "5MiB/s" or "" for unlimited
max = ""             # Combined read+write limit
priority = 0
tmpfs_size = ""      # "" = disk-backed /tmp (default), "4GiB" = RAM-backed

[limits.runtime]
max_duration = ""    # "2h", "30m" or "" for unlimited
max_processes = 0    # 0 for unlimited
auto_stop = true
stop_graceful = true

[git]
writable_hooks = false  # Allow container to write .git/hooks

[security]
# host_immutable = true        # Apply chattr +i to protected paths (default: true)
# protected_paths = [".git/hooks", ".git/config", ".husky", ".vscode"]
# additional_protected_paths = [".idea", "Makefile"]
# disable_protection = false

[timezone]
mode = "host"              # "host" (inherit from host, default), "fixed", or "utc"
# name = "Europe/Warsaw"   # IANA timezone name, only used when mode = "fixed"

[monitoring]
# enabled = false                  # Enable background security monitoring
# auto_pause_on_high = true        # Pause container on high-severity threats
# auto_kill_on_critical = true     # Kill container on critical threats
# poll_interval_sec = 2
# file_read_threshold_mb = 50.0    # Alert if >N MB read in poll interval
# file_read_rate_mb_per_sec = 10.0 # Alert on sustained read rate
# audit_log_retention_days = 30

[monitoring.nft]
# enabled = false                  # Enable nftables network monitoring
# rate_limit_per_second = 100
# dns_query_threshold = 100        # Alert if >N DNS queries/min
# log_dns_queries = true
# lima_host = ""                   # Lima host for macOS (e.g., "lima-default")

# === Profiles ===
# Profiles are self-contained directories under profiles/.
# See the Profiles wiki page for full documentation.
#
# Directory structure:
#   .coi/profiles/rust-dev/config.toml
#   .coi/profiles/python-ml/config.toml
#
# Use: coi shell --profile rust-dev
# List: coi profile list
# Show: coi profile info rust-dev
```

## Environment Variables

These environment variables override config file values (but are overridden by operational CLI flags):

| Variable | Effect |
|----------|--------|
| `COI_CONFIG` | Path to a custom config file (loaded after project config) |
| `CLAUDE_ON_INCUS_IMAGE` | Override default image |
| `CLAUDE_ON_INCUS_SESSIONS_DIR` | Override sessions directory |
| `CLAUDE_ON_INCUS_STORAGE_DIR` | Override storage directory |
| `CLAUDE_ON_INCUS_PERSISTENT` | Set `true` or `1` for persistent mode |
| `COI_LIMIT_CPU` | CPU count limit |
| `COI_LIMIT_CPU_ALLOWANCE` | CPU allowance limit |
| `COI_LIMIT_MEMORY` | Memory limit |
| `COI_LIMIT_MEMORY_SWAP` | Swap limit |
| `COI_LIMIT_DISK_READ` | Disk read rate limit |
| `COI_LIMIT_DISK_WRITE` | Disk write rate limit |
| `COI_LIMIT_DURATION` | Maximum runtime duration |

## CLI Flags

Only operational flags remain on the CLI. All container customization (network, mounts, environment, SSH, monitoring, timezone, resource limits, etc.) is now configured exclusively via config files or [profiles](Profiles).

**Kept operational flags:**

```bash
coi shell \
  --workspace /path/to/project \
  --slot 2 \
  --persistent \
  --resume \
  --profile rust-dev \
  --image coi-custom
```

**Shell-only flags:**

```bash
coi shell --debug          # Launch bash instead of AI tool (for debugging)
coi shell --background     # Run in background
coi shell --tmux           # Attach to tmux session
coi shell --container NAME # Target specific container
coi shell --tool opencode  # Select AI tool
```

## Sandbox Context File

COI automatically injects a `~/SANDBOX_CONTEXT.md` file into every container. This file describes the sandbox environment to AI tools — workspace path, network mode, persistence, SSH agent availability, Docker support, user privileges, and limitations.

The file is rendered from a built-in template with session-specific values and regenerated on every session start (including resume).

### Auto-Context Injection

By default (`auto_context = true`), COI also injects the sandbox context into each tool's native context-loading mechanism so tools automatically load it at session start without any manual configuration:

- **Claude Code**: Sandbox context is written to `~/.claude/CLAUDE.md`, which Claude auto-reads at every session start. If a host `CLAUDE.md` exists with user instructions, those are preserved and sandbox context is appended with a `# COI Sandbox Context` separator.
- **OpenCode**: The `instructions` field in `opencode.json` is set to reference `~/SANDBOX_CONTEXT.md`, so OpenCode loads it automatically.

To disable auto-context injection (the `~/SANDBOX_CONTEXT.md` file is still created):

```toml
[tool]
auto_context = false
```

**Override with a custom file:**

```toml
[tool]
context_file = "~/my-sandbox-context.md"
```

When `context_file` is set, the custom file is used instead of the built-in template. Supports `~` expansion.

## Profiles

Profiles are self-contained directories that bundle image, tool, limits, mounts, build scripts, context files, and environment into named templates. Each profile lives in a `profiles/NAME/` directory with its own `config.toml`.

```bash
coi shell --profile rust-dev    # Use a profile
coi profile list                # List all profiles
coi profile info rust-dev       # Show profile details
coi profile create rust-dev --image coi-rust --inherits default
coi profile edit rust-dev       # Open profile config.toml in $EDITOR
coi profile delete rust-dev     # Delete profile directory
```

Profile directories are scanned from `~/.coi/profiles/` (user) and `./.coi/profiles/` (project). Operational CLI flags always override profile settings.

See the **[Profiles](Profiles)** wiki page for complete documentation including config reference, inheritance, context files, build scripts, and the `create`/`edit`/`delete` commands.
