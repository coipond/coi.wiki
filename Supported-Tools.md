# Supported AI Coding Tools

COI supports multiple AI coding assistants through a pluggable tool abstraction.

## Currently Supported

### Claude Code (default)

Anthropic's official CLI tool for AI-assisted coding.

```bash
# Use Claude Code (default)
coi shell
```

```toml
# Explicit tool selection (config or profile; the --tool flag was removed in v0.10.0)
[tool]
name = "claude"
```

**Configuration:**
- Config directory: `~/.claude/`
- Session storage: `~/.coi/sessions-claude/`
- Resume: `coi shell --resume` (auto-continues last conversation)

**Claude-Specific Settings:**

You can configure Claude Code-specific settings in your `.coi/config.toml`:

```toml
[tool]
name = "claude"

[tool.claude]
effort_level = "medium"  # "low", "medium", "high", "xhigh", "max", or "auto"
```

The `effort_level` setting controls Claude's response thoroughness. By default it is unset, leaving the user in control of the effort level interactively inside Claude; when set, COI injects the configured level into the session. Either way, COI suppresses the interactive effort selection prompt during autonomous shell sessions.

**Requirements:**
- Claude account (shows login screen if not authenticated)
- API access via Anthropic or AWS Bedrock

### opencode

Open-source AI coding agent from [opencode.ai](https://opencode.ai).

```toml
# Select opencode in .coi/config.toml, ~/.coi/config.toml, or a profile
[tool]
name = "opencode"
```

A per-tool [profile](Profiles) is the ergonomic equivalent of the removed `--tool` flag: `coi shell --profile opencode-dev` carries the tool's whole setup, not just its name.

**Configuration:**
- Config file: `~/.config/opencode/opencode.json` (XDG-compliant location)
- Session storage: `.opencode/` in workspace directory (SQLite database)
- Resume: `coi shell --resume` with `[tool] name = "opencode"` configured (or `--continue`, both are aliases)

**Requirements:**
- API key required (unlike Claude, opencode won't start without one)
- Set `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` environment variable
- Or configure in `~/.opencode.json`:

```json
{
  "providers": {
    "anthropic": {
      "apiKey": "sk-ant-..."
    }
  }
}
```

**Key Differences from Claude:**

| Feature | Claude Code | opencode |
|---------|-------------|----------|
| Login screen | Shows if no API key | Fails if no API key |
| Session storage | `~/.claude/` (home dir) | `.opencode/` (workspace, SQLite) |
| Resume behavior | `--resume` continues last conversation | `--resume` or `--continue` (identical aliases) |
| Config location | `~/.claude/` directory | `~/.config/opencode/opencode.json` |
| Permission bypass | Auto-injected into settings.json | Auto-injected `"permission": {"*": "allow"}` |

### pi

AI coding assistant from [pi.dev](https://pi.dev).

```toml
# Select pi in .coi/config.toml, ~/.coi/config.toml, or a profile
[tool]
name = "pi"
```

**Configuration:**
- Config directory: `~/.pi/agent/`
- Essential config files copied from host: `settings.json`, `models.json`, `auth.json`, `AGENTS.md`
- Session storage: redirected to `.pi-sessions/` in the workspace (via `PI_CODING_AGENT_SESSION_DIR`) so sessions survive ephemeral container recreation
- Resume: `coi shell --resume` with `[tool] name = "pi"` configured (pi auto-continues via `--continue`; it manages its own session discovery)

**Context injection:** pi has no permission-bypass system (it runs autonomously without a permission gate), so `permission_mode` is effectively a no-op. Sandbox context is injected by symlinking `~/.pi/agent/APPEND_SYSTEM.md` to `~/SANDBOX_CONTEXT.md` — pi appends `APPEND_SYSTEM.md` to its system prompt without replacing your `AGENTS.md`.

**Requirements:**
- pi authenticated (`auth.json`) or an API key forwarded via `forward_env`

### omp (Oh My Pi)

[Oh My Pi (`omp`)](https://github.com/can1357/oh-my-pi), a coding agent in the pi family.

```toml
# Select omp in .coi/config.toml, ~/.coi/config.toml, or a profile
[tool]
name = "omp"
```

**Not in the default image** - omp is opt-in at build time. Add it to the agent set and rebuild:

```toml
[container.build]
agents = ["claude", "omp"]   # omit this key to install ALL supported agents
```
```bash
coi build --force
```

**Configuration:**
- Config directory: `~/.omp/`
- Session storage: redirected to the workspace mount (via `OMP_SESSION_DIR`) so sessions survive ephemeral container recreation — the same mechanism `pi` uses
- Context injection: the sandbox context is wired into omp's config dir at `~/.omp/APPEND_SYSTEM.md` (appended to omp's system prompt, like pi's `APPEND_SYSTEM.md`)

**Note:** the session-dir and system-prompt mechanisms are modeled on `pi`'s and should be validated against the omp version you run.

### Codex CLI

OpenAI's coding agent, [Codex CLI](https://developers.openai.com/codex/cli).

```toml
# Select codex in .coi/config.toml, ~/.coi/config.toml, or a profile
[tool]
name = "codex"

# Optional model / reasoning knobs
[tool.codex]
# model = "o4-mini"          # -> codex -m <model>
# reasoning_effort = "high"  # -> codex -c model_reasoning_effort=high
```

**Not in the default image** - Codex is opt-in at build time. Add it to the agent set and rebuild:

```toml
[container.build]
agents = ["claude", "codex"]   # omit this key to install ALL supported agents
```
```bash
coi build --force
```

If your configured tool is missing from the image, coi warns before launch rather than failing with `exit 127`.

**Permission mode:** `bypass` (default) maps to `--dangerously-bypass-approvals-and-sandbox` - the Incus container is the sandbox, codex's own Landlock sandbox may not work nested inside it, and the flag also skips the first-run folder-trust prompt. `interactive` keeps codex's own approval prompts (`-s workspace-write -a on-request`).

**Configuration:**
- Config directory: `~/.codex/`
- Host files seeded into the container: `auth.json`, `config.toml`, `AGENTS.md` (via the same credential catalog claude/opencode/pi use).
- Unlike the others there is **no settings-file injection** - codex config is TOML while coi's settings merge is JSON-only, so `config.toml` is copied verbatim and everything coi controls is passed as launch flags (centralized in `CodexTool.BuildCommand`).
- Context injection: the sandbox context block is written into `~/.codex/AGENTS.md` (container-global - never the workspace `AGENTS.md`, which lives on the host bind-mount).
- Resume: `coi shell --resume` discovers the newest `sessions/**/rollout-*.jsonl` UUID and runs `codex resume <uuid>`, falling back to `codex resume --last`.
- The workspace `.codex/config.toml` is a protected path (read-only + placeholder), like `.claude/settings.json`, so a contained agent can't plant a host-auto-executed command (notify hooks, MCP launchers).

**Authentication:** log in on the host first with `codex login`, and coi seeds `~/.codex/auth.json` into the container. If the host stores credentials in the OS keyring (no `auth.json`) or you've never logged in, authenticate inside the container with `codex login --device-auth` (needs device-auth enabled in your org) or `codex login --with-api-key` - the plain `codex login` browser flow can't work in a container because its OAuth localhost callback is unreachable from the host browser.

## Passing API Keys

For opencode, pi, and other tools that require API keys:

```toml
# Via forward_env in config (~/.coi/config.toml)
[defaults]
forward_env = ["ANTHROPIC_API_KEY"]
```

```bash
# Via host config file (copied into container automatically)
# ~/.opencode.json on host is copied and merged with permission bypass
```

## Tool Selection

Tool selection is config-only (as of v0.10.0 — the `--tool` flag was removed). For per-invocation switching, use a per-tool [profile](Profiles): `coi shell --profile opencode-dev`.

### Per-Project (.coi/config.toml)

```toml
# .coi/config.toml in project root
[tool]
name = "opencode"
```

> **Migration from 0.7.x:** Project config has moved from `.coi.toml` to `.coi/config.toml`. See [Configuration](Configuration#per-repository-configuration) for details.

### Global Default (~/.coi/config.toml)

```toml
[tool]
name = "opencode"
```

**Precedence:** profile (`--profile`) > `.coi/config.toml` > global config > `"claude"` (default)

## Tool Credentials and Third-Party Providers

The credential files each built-in tool needs (listed under "Configuration" above) come from COI's embedded **credential catalog** and are copied into fresh containers automatically — pushed, chowned to the container user, never bind-mounted. As of v0.10.0 the same catalog serves tools that *aren't* COI-managed AI tools: a profile or config can reference a named bundle, or declare an ad-hoc file, via `[[credentials]]`:

```toml
# e.g. a profile that runs Claude through Ollama Cloud
[[credentials]]
bundle = "ollama"          # copies ~/.ollama/id_ed25519 into the container, mode 0600
```

See [Configuration](Configuration) for the ad-hoc form and the trust model (ad-hoc entries from untrusted project configs are gated behind `coi trust`).

## Permission Mode

By default, COI bypasses all permission prompts inside containers so tools run autonomously. If you prefer a **human-in-the-loop** workflow where the tool asks before running commands, set `permission_mode` under `[tool]`:

```toml
# .coi/config.toml or ~/.coi/config.toml
[tool]
permission_mode = "interactive"  # "bypass" (default) or "interactive"
```

| Mode | Claude Code | opencode |
|------|-------------|----------|
| `bypass` (default) | `--permission-mode bypassPermissions` flag + bypass settings injected into `settings.json` | `"permission": {"*": "allow"}` injected into `opencode.json` |
| `interactive` | No bypass flag or settings - Claude asks before running commands | No permission bypass injected - opencode asks before running commands |

**Notes:**
- This is a cross-cutting setting that applies to whichever tool is active
- Effort level settings (for Claude) are always injected regardless of permission mode
- Empty or omitted value defaults to `"bypass"` for backward compatibility

## Adding New Tools

COI's tool abstraction makes it straightforward to add new AI coding assistants. Each tool implements the `Tool` interface:

```go
type Tool interface {
    Name() string
    Binary() string
    ConfigDirName() string
    SessionsDirName() string
    BuildCommand(sessionID string, resume bool, resumeSessionID string) []string
    DiscoverSessionID(stateDir string) string
    GetSandboxSettings() map[string]interface{}
}
```

Tools that use a config directory (most tools) should also implement `ToolWithConfigDirFiles`, which tells COI which files to copy from the host and where to inject sandbox settings:

```go
type ToolWithConfigDirFiles interface {
    Tool
    EssentialConfigFiles() []string       // Files to copy from host config dir
    SandboxSettingsFileName() string      // File to inject sandbox/bypass settings into
    StateConfigFileName() string          // Sibling state file (e.g. ".claude.json"), "" if none
    AlwaysSetupConfig() bool              // Run config setup even when the host config dir is absent
}
```

Tools that support configurable reasoning effort (like Claude) can implement `ToolWithEffortLevel`:

```go
type ToolWithEffortLevel interface {
    Tool
    SetEffortLevel(level string)  // "low", "medium", "high", "xhigh", "max", or "auto"
}
```

Tools that support configurable permission modes can implement `ToolWithPermissionMode`:

```go
type ToolWithPermissionMode interface {
    Tool
    SetPermissionMode(mode string)  // "bypass" (default) or "interactive"
}
```

Tools that support auto-loading context from a file (like Claude's `~/.claude/CLAUDE.md`) can implement `ToolWithAutoContextFile`:

```go
type ToolWithAutoContextFile interface {
    Tool
    AutoContextFile() string  // Path relative to home dir (e.g. ".claude/CLAUDE.md")
}
```

Tools that reference the context file path in their config (like OpenCode's `instructions` field) can implement `ToolWithAutoContextPath`:

```go
type ToolWithAutoContextPath interface {
    Tool
    SetAutoContextPath(path string)  // Absolute path to sandbox context file
}
```

See `internal/tool/tool.go` and `internal/tool/opencode.go` for complete examples.

## Sandbox Context File

COI automatically injects a `~/SANDBOX_CONTEXT.md` file into every container, describing the sandbox environment to AI tools. This is part of COI's isolation model — tools receive accurate information about what they can and cannot do without needing host configuration. See [Architecture and Security Model](Architecture-and-Security-Model) for how this fits into the broader security design. This includes:

- Workspace path and home directory
- OS and architecture
- Container mode (ephemeral/persistent)
- Network mode and restrictions
- SSH agent availability
- Docker availability
- User privileges and sudo access
- Protected paths and limitations

The file is rendered from a built-in template with session-specific values and regenerated on every session start (including resume), so AI tools always have current information about their environment.

### Auto-Context Injection

By default, COI also injects the sandbox context into each tool's native context-loading mechanism (`auto_context = true`):

- **Claude Code**: Sandbox context is written to `~/.claude/CLAUDE.md`, which Claude auto-reads at every session start. If the host has a `CLAUDE.md` with user instructions, those are preserved: the sandbox context is written as a single marker-delimited managed block (`# BEGIN COI Sandbox Context (managed by coi - do not edit this block)` … `# END COI Sandbox Context (managed by coi)`), and injection is idempotent — each session replaces the managed block with one fresh copy, healing any duplicated pre-v0.11.1 copies, while non-managed content is left untouched.
- **OpenCode**: The `instructions` field in `opencode.json` is set to reference `~/SANDBOX_CONTEXT.md`.

This means AI tools automatically have full sandbox awareness without users needing to manually reference `~/SANDBOX_CONTEXT.md`.

To disable (the `~/SANDBOX_CONTEXT.md` file is still created):

```toml
[tool]
auto_context = false
```

**Override with a custom file:**

```toml
[tool]
context_file = "~/my-sandbox-context.md"
```

When `context_file` is set, COI uses your custom file instead of the built-in template. Supports `~` expansion.

**Machine-readable companion (`~/SANDBOX_CONTEXT.json`):**

For programmatic consumers, COI can also emit a structured, versioned JSON
companion to the Markdown context. Enable it with `context_json`:

```toml
[tool]
context_json = true                      # also write ~/SANDBOX_CONTEXT.json
context_json_file = "~/my-context.json"  # optional: use your own file instead of the built-in template
```

Custom context files (`context_file` / `context_json_file`) are honored **only
from trusted-scope config** (`~/.coi/config.toml` / `$COI_CONFIG`), not from an
untrusted project `./.coi/config.toml`.

## Coming Soon

- **Aider** - AI pair programming in your terminal
- **Cursor** - AI-first code editor (CLI mode)

The tool abstraction layer makes it easy to add support for new AI coding assistants as they become available.

---

## See Also

- [Configuration](Configuration) - Tool-specific configuration options
- [Profiles](Profiles) - Per-profile tool selection
- [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) - How tools run inside containers
- [Architecture and Security Model](Architecture-and-Security-Model) - How sandbox context injection fits into the security model
