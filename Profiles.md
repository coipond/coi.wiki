Profiles are reusable, self-contained container configurations. Each profile bundles image, tool settings, limits, mounts, build scripts, environment variables, network config, and optional context files into a named directory.

## Directory Structure

Each profile is a directory under `profiles/` containing a `config.toml` and optional supporting files:

```
.coi/
├── config.toml              # project config
└── profiles/
    ├── rust-dev/
    │   ├── config.toml      # profile config
    │   ├── build.sh         # profile-specific build script
    │   └── CONTEXT.md       # AI agent context (appended to sandbox context)
    └── python-ml/
        ├── config.toml
        └── setup.sh
```

Profile directories are scanned at all config levels:

| Priority | Location |
|----------|----------|
| 1 (lowest) | `/etc/coi/profiles/NAME/config.toml` |
| 2 | `~/.config/coi/profiles/NAME/config.toml` |
| 3 (highest) | `.coi/profiles/NAME/config.toml` |

If the same profile name exists at multiple levels, the highest-precedence source wins. Operational CLI flags (`--persistent`, `--slot`, etc.) always override profile settings.

## Profile Config Reference

A profile `config.toml` uses the same sections as the main config. All fields are optional — only set what you want to override.

```toml
# .coi/profiles/rust-dev/config.toml

image = "coi-rust"
persistent = true
context = "CONTEXT.md"                    # context file (see below)
forward_env = ["CARGO_REGISTRY_TOKEN"]

[environment]
RUST_BACKTRACE = "1"

[tool]
name = "claude"
permission_mode = "bypass"

[tool.claude]
effort_level = "high"

[build]
base = "coi"
script = "build.sh"           # resolved relative to this config.toml

[[mounts]]
host = "~/.cargo"
container = "/home/code/.cargo"

[network]
mode = "restricted"
# allowed_domains = ["crates.io", "github.com"]

[limits.cpu]
count = "4"

[limits.memory]
limit = "4GiB"

[limits.runtime]
max_duration = "4h"
```

### Available Fields

| Field | Type | Description |
|-------|------|-------------|
| `image` | string | Container image to use |
| `persistent` | bool | Keep container between sessions |
| `context` | string | Path to context file (see [Context Files](#context-files)) |
| `forward_env` | string[] | Host env vars to forward into the container |
| `[environment]` | map | Static environment variables |
| `[tool]` | section | AI tool config (`name`, `binary`, `permission_mode`, `context_file`, `auto_context`) |
| `[tool.claude]` | section | Claude-specific settings (`effort_level`) |
| `[build]` | section | Custom image build (`base`, `script`, `commands`) |
| `[[mounts]]` | array | Additional mount points (`host`, `container`, `readonly`) |
| `[network]` | section | Network isolation (`mode`, `allowed_domains`) |
| `[limits.cpu]` | section | CPU limits (`count`, `allowance`, `priority`) |
| `[limits.memory]` | section | Memory limits (`limit`, `enforce`, `swap`) |
| `[limits.disk]` | section | Disk I/O limits (`read`, `write`, `max`) |
| `[limits.runtime]` | section | Runtime limits (`max_duration`, `max_processes`) |

## Context Files

Profiles can include a context file — a markdown file with AI-agent-specific instructions that gets automatically appended to the sandbox context when the profile is used.

```toml
# .coi/profiles/python-ml/config.toml
context = "CONTEXT.md"
```

```markdown
<!-- .coi/profiles/python-ml/CONTEXT.md -->
## Python ML Project Guidelines

- Use pytest for all testing
- Follow PEP 8 style conventions
- Use type hints for all function signatures
- Prefer numpy vectorized operations over loops
```

### How It Works

When `coi shell --profile python-ml` is used:

1. The context file path is resolved relative to the profile directory (absolute and `~` paths also work)
2. The file is validated — if it doesn't exist, the session fails with a clear error
3. The content is appended to `~/SANDBOX_CONTEXT.md` under a `# User-Provided Profile Context` heading
4. The content is also appended to tool-native auto-context files (e.g., `~/.claude/CLAUDE.md` for Claude Code)

This means the AI agent automatically receives your profile-specific instructions on top of the standard sandbox environment info — no manual setup needed.

### Naming

The context file can be named anything (not just `CONTEXT.md`). The `context` field just needs to point to a valid file:

```toml
context = "instructions.md"
context = "AI_GUIDELINES.md"
context = "../shared/common-context.md"    # relative paths work
context = "~/global-context.md"            # tilde expansion works
```

## Build Scripts

Profiles can specify a build script that runs on top of a base image to create a custom container image:

```toml
[build]
base = "coi"              # base image to build on
script = "build.sh"       # script path (relative to profile dir)
```

The script is resolved relative to the profile directory. Example build script:

```bash
#!/bin/bash
# .coi/profiles/rust-dev/build.sh
apt-get update && apt-get install -y rustup
rustup default stable
```

You can also use inline commands instead of a script:

```toml
[build]
base = "coi"
commands = ["apt-get update", "apt-get install -y rustup"]
```

## Commands

### List Profiles

```bash
coi profile list
```

Shows all loaded profiles in a table:

```
NAME        IMAGE      PERSISTENT  SOURCE
python-ml   coi        -           .coi/profiles/python-ml/config.toml
rust-dev    coi-rust   true        .coi/profiles/rust-dev/config.toml
limited     coi        false       ~/.config/coi/profiles/limited/config.toml
```

### Show Profile Details

```bash
coi profile show rust-dev
```

Displays the full configuration of a named profile:

```
Profile: rust-dev
Source:  .coi/profiles/rust-dev/config.toml

image = "coi-rust"
context = "/path/to/.coi/profiles/rust-dev/CONTEXT.md"
persistent = true
forward_env = ["CARGO_REGISTRY_TOKEN"]

[environment]
RUST_BACKTRACE = "1"

[tool]
name = "claude"
permission_mode = "bypass"

[tool.claude]
effort_level = "high"

[build]
base = "coi"
script = "/path/to/.coi/profiles/rust-dev/build.sh"

[limits.cpu]
count = "4"
```

### Use a Profile

```bash
coi shell --profile rust-dev
```

Profile settings are merged into the running config. CLI flags override profile values:

```bash
# Uses rust-dev profile but overrides persistence
coi shell --profile rust-dev --persistent
```

## Examples

### Minimal Profile

```toml
# .coi/profiles/quick/config.toml
persistent = false

[limits.runtime]
max_duration = "30m"
```

### Full-Stack Development

```toml
# .coi/profiles/fullstack/config.toml
image = "coi"
persistent = true
forward_env = ["GITHUB_TOKEN", "DATABASE_URL"]

[environment]
NODE_ENV = "development"

[tool]
name = "claude"
permission_mode = "bypass"

[[mounts]]
host = "~/.npm"
container = "/home/code/.npm"

[limits.cpu]
count = "4"

[limits.memory]
limit = "8GiB"
```

### Restricted Research

```toml
# .coi/profiles/research/config.toml
context = "CONTEXT.md"

[tool]
name = "claude"
permission_mode = "interactive"

[network]
mode = "allowlist"
allowed_domains = ["github.com", "stackoverflow.com", "docs.python.org"]

[limits.runtime]
max_duration = "1h"

[limits.memory]
limit = "2GiB"
```

## Validation

- Profile directories without a `config.toml` are silently skipped
- Invalid TOML in a profile `config.toml` causes a fatal error at config load time
- Missing context files are validated at `--profile` usage time (not at config load) — this allows profiles to be loaded from all sources without requiring every referenced file to exist
- Missing build scripts are validated at `--profile` usage time
- `coi profile show` displays all resolved paths (build scripts, context files) so you can verify they're correct
