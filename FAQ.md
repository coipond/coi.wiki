## Why does my agent freeze completely with no error?

The most common cause is a full `/tmp`. The agent writes gigabytes of temp data (package tarballs, compiler artefacts, test output) and the RAM-backed tmpfs silently fills up. The kernel blocks every subsequent write with `ENOSPC` and tools freeze waiting for I/O that will never complete.

Quick check:
```bash
incus exec <container-name> -- df -h /tmp
```

If it shows 100% used, either the storage pool itself is full (check `incus storage info default`) or you have opted into a RAM-backed tmpfs. To switch to the unlimited disk-backed default, remove or clear the setting:
```toml
[limits.disk]
tmpfs_size = ""   # default — use container root disk, no size cap
```
Or opt into a RAM-backed cap if you prefer speed over capacity:
```toml
[limits.disk]
tmpfs_size = "8GiB"
```

See [Troubleshooting → Agent Freezes Completely Mid-Task](Troubleshooting#agent-freezes-completely-mid-task) for full diagnosis steps, immediate fixes without restarting, and the `TMPDIR` workaround for very large builds.

## How is COI different from Docker Sandboxes?

Docker Sandboxes is a Docker Desktop feature that uses microVMs for isolation on macOS/Windows. On Linux, it falls back to traditional containers. COI is built specifically for Linux using Incus system containers:
- **No Docker Desktop needed** - COI uses Incus (fully open source), while Docker Sandboxes requires Docker Desktop (not open source, commercial licensing for organizations)
- **System containers, not microVMs** - One clean isolation layer vs. containers-in-VMs complexity
- **Linux-first design** - Built for Linux from day one, not as an afterthought

## How is COI different from DevContainers?

**Purpose:** DevContainers are for setting up development environments. COI is for securely running AI coding tools that need broad system access.

**Security model:**
- **DevContainers** - Your code runs in the container, but typically with your host credentials mounted
- **COI** - AI tools run in isolated containers **without** your credentials. Only your workspace is mounted, nothing else unless explicitly configured

**Architecture:**
- **DevContainers** - Application containers (Docker) without init systems
- **COI** - System containers (Incus) with full systemd, can run Docker inside

## Can I run COI on Windows?

Not directly. Incus is Linux-only. However, you can:

1. **WSL2 (Windows Subsystem for Linux)** - Install a Linux distribution in WSL2, then install Incus and COI inside WSL2
2. **VM** - Run a Linux VM (Ubuntu, Debian, etc.) and install COI there

Note: Windows support via WSL2 is experimental and not officially tested. Linux or macOS (via Colima/Lima) are the recommended platforms.

## Does COI prevent prompt injection attacks?

**No**, COI does not prevent prompt injection. What COI **does** protect against:

- ✅ **Credential exposure** - Your SSH keys, environment variables, and API tokens are not accessible to AI tools
- ✅ **Host system access** - AI tools can't access your entire filesystem, only the mounted workspace
- ✅ **Lateral movement** - Network isolation prevents access to local network resources (in restricted mode)
- ✅ **Remote code execution blast radius** - Built-in firewalld networking limits access to private networks and metadata services in restricted mode, and allowlist mode can constrain egress to approved domains/IPs, reducing (but not eliminating) data exfiltration and command-and-control risk
- ✅ **Persistent damage** - Ephemeral containers mean any malicious modifications are discarded
- ✅ **Real-time threat detection** - Security monitoring detects reverse shells, data exfiltration attempts, and malicious patterns, automatically pausing or killing the container (see [Security Monitoring](Security-Monitoring))

What COI **doesn't** protect against:

- ❌ **Prompt injection** - Malicious prompts can still trick the AI into generating harmful code, but even if the AI goes rogue, damage is limited to your workspace by filesystem isolation and network controls
- ❌ **API key leakage via AI** - If you give the AI your API key, it could be prompted to send it elsewhere
- ❌ **Insecure code generation** - AI-generated code might have vulnerabilities (SQL injection, XSS, etc.)

**Best practices:**

- Review AI-generated code before committing
- Don't mount sensitive credentials into containers
- Use network isolation (restricted/allowlist modes) to limit data exfiltration
- Enable security monitoring with `--monitor` flag for untrusted projects
- Review audit logs after sessions: `cat ~/.coi/audit/<container-name>.jsonl`
- Commit AI changes with git hooks disabled (see [Security Best Practices](https://github.com/mensfeld/code-on-incus#security-best-practices))

## What about API key security?

**If the API key is for the AI tool itself** (e.g., Anthropic API key for Claude):
- Store it in your host `~/.claude/settings.json` or similar config
- COI can mount this file read-only if you enable `mount_claude_config = true` in config
- The AI tool uses the key to authenticate, but it's not available to arbitrary commands in the container
- **Financial blast radius:** For subscription models (e.g., Claude Pro/Max), worst case is exhausting your daily quota. For pay-per-token models, set spending caps on your API key to limit potential abuse

**If you're giving API keys to the AI for it to use** (e.g., AWS keys for the AI to deploy things):
- **Don't do this unless you fully trust the project and AI's capabilities**
- COI isolation prevents credential leakage to your host, but a compromised AI could still misuse those credentials
- Use temporary/scoped credentials with minimal permissions
- Prefer explicit mounting of credentials rather than storing them in the workspace

## Can I preserve the workspace path inside the container?

**Yes.** By default, your project is mounted at `/workspace` inside the container. If you need the container workspace to use the same absolute path as on your host (useful for tools that store session data relative to the workspace directory), enable `preserve_workspace_path`:

```toml
# .coi.toml or ~/.config/coi/config.toml
[container]
preserve_workspace_path = true
```

With this enabled, if your project is at `/home/user/projects/my-app`, it will be mounted at the same path inside the container.

## Is this really simpler than just running Claude Code directly?

**First-time setup:** `coi build` (one time, 5-10 minutes), then `coi shell` - that's it!

**After setup:** Just `cd your-project && coi shell` - same simplicity as running Claude Code directly, but with:
- ✅ Automatic file ownership (no permission issues)
- ✅ Credential isolation (your SSH keys safe)
- ✅ Session save/resume (continue later)
- ✅ Parallel sessions (multiple workspaces/slots)
- ✅ Clean environment (no host pollution)

The complexity is hidden. You get security and isolation with the same simple workflow.

## Can I use Docker and Docker Compose inside COI?

**Yes.** COI automatically enables Docker support flags (`security.nesting`, `security.syscalls.intercept.mknod`, `security.syscalls.intercept.setxattr`) on session containers. Docker and Docker Compose work out of the box without any additional configuration.

Docker commands also work without `sudo` — the container's `code` user is added to the `docker` group, and the Docker socket is configured with the correct group ownership.

If Docker commands fail, verify that:
1. Your COI image was built with the latest `coi build`
2. You're using `coi shell` (not raw `incus exec`)

## How do I add extra context files (agents, rules, configs) into my container?

Use the `--mount` flag or config file mounts to bring additional host directories into the container. The key rule is: **mount subdirectories, not the parent config directory** — mounting the entire config directory (e.g., `~/.config/opencode`) will conflict with COI's own config setup and can wipe your config files.

**Via CLI flag:**

```bash
# Mount opencode agents directory
coi shell --tool opencode --mount ~/.config/opencode/agents:/home/code/.config/opencode/agents

# Mount Claude CLAUDE.md or other context files
coi shell --mount ~/my-global-rules:/home/code/.claude
```

**Via config file (`~/.config/coi/config.toml`):**

```toml
# Mount specific subdirectories — NOT the parent config dir
[[mounts.default]]
host = "~/.config/opencode/agents"
container = "/home/code/.config/opencode/agents"
```

**Common use cases:**

| What to mount | Host path | Container path |
|---------------|-----------|----------------|
| opencode custom agents | `~/.config/opencode/agents` | `/home/code/.config/opencode/agents` |
| opencode global AGENTS.md | `~/.config/opencode/AGENTS.md` | `/home/code/.config/opencode/AGENTS.md` |
| Shared coding standards | `~/my-standards` | `/home/code/standards` |

**Do not mount** the entire `~/.config/opencode` or `~/.claude` directory — COI manages those automatically and mounting over them will cause config files to be wiped on both host and container.

## What is Incus? (Is it the same as tmux?)

**No, Incus is not tmux.** They're completely different tools:

**Incus** - Linux container and VM manager (like Docker, but for system containers)
- Manages containers with full operating systems inside
- Provides isolation, networking, storage, etc.
- COI uses Incus to create isolated environments

**tmux** - Terminal multiplexer for managing shell sessions
- Lets you detach/reattach terminal sessions
- COI uses tmux *inside* containers to manage AI tool sessions

**In COI:** Incus creates the container, tmux runs inside it to manage your session with the AI tool.

## Why should I trust this?

Fair question! Here's what makes COI trustworthy:

**Open Source** - Full source code at github.com/mensfeld/code-on-incus (MIT license)
- Review the code yourself
- Community can audit and contribute
- No hidden behavior

**Transparent architecture:**
- Uses standard Linux tools (Incus, tmux, systemd)
- No custom daemons or proprietary components
- Easy to inspect running containers (`incus list`, `incus exec`)

**Security by design:**
- Credentials isolated by default (not mounted unless you configure it)
- Network isolation with firewalld (blocks private networks by default)
- Workspace-only mounting (AI can't access your entire filesystem)

**Active development** - Regular updates, responsive to issues, community-driven improvements

## Do I need to give COI "full access"?

**COI itself doesn't need "full access" to anything.** Here's what actually happens:

**COI requires:**
- Incus permissions (you must be in `incus-admin` group)
- Access to your workspace directory (the project you're working on)
- Optional: firewalld sudo for network isolation (you can use `--network=open` to avoid this)

**What AI tools can access:**
- ✅ **Your workspace only** - The project directory you explicitly mount
- ✅ **Container filesystem** - Temporary files that get deleted (ephemeral mode)
- ❌ **Your SSH keys** - Not accessible unless you explicitly mount `~/.ssh`
- ❌ **Your home directory** - Not accessible
- ❌ **Your environment variables** - Not passed to the container
- ❌ **Your local network** - Blocked by default (restricted mode)

You control what gets mounted. By default, COI is locked down.

## Quick Comparison: COI vs. Other Tools

| Tool | Purpose | Credentials Isolated | AI Tool Support | Session Management | Best For |
|------|---------|---------------------|-----------------|-------------------|----------|
| **COI** | AI coding isolation | ✅ Yes (default) | Built-in | Auto save/resume | Running AI coding tools securely |
| **Docker Sandboxes** | AI tool isolation | ✅ Yes | Limited | Manual | macOS/Windows users (requires Docker Desktop) |
| **DevContainers** | Dev environment | ❌ No (typically mounted) | Manual | Manual | Reproducible development environments |
| **Distrobox** | Desktop apps/dev | ❌ No (shares home) | Manual | Manual | Running apps from different distros |
| **Bare metal** | Direct execution | ❌ No (full access) | Manual | None | Maximum performance, trusted environments |

**Choose COI if:** You want AI to modify code without credential exposure, automatic session management, and strong isolation.
