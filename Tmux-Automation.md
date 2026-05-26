# Tmux Automation

Interact with running AI coding sessions for automation workflows.

## List Sessions

```bash
# List all active tmux sessions
coi tmux list
```

## Send Commands

Send commands or prompts to a running AI session:

```bash
# Send a prompt to the AI
coi tmux send coi-abc12345-1 "write a hello world script"

# Send an exit command
coi tmux send coi-abc12345-1 "/exit"

# Send multiple commands
coi tmux send coi-abc12345-1 "run tests"
coi tmux send coi-abc12345-1 "fix any failures"
```

## Capture Output

Capture the current visible output from a session:

```bash
# Capture output from specific session
coi tmux capture coi-abc12345-1
```

## Automation Use Cases

### Batch Processing

```bash
#!/bin/bash
# Process multiple prompts in sequence
for prompt in "create tests" "document code" "optimize performance"; do
  coi tmux send my-session "$prompt"
  sleep 60  # Wait for AI to complete
  coi tmux capture my-session > "output-${prompt// /-}.txt"
done
```

### CI/CD Integration

```bash
# Start session, run AI task, capture results
coi shell --persistent &
sleep 5
coi tmux send coi-workspace-1 "analyze code for security issues"
sleep 120
coi tmux capture coi-workspace-1 > security-report.txt
coi shutdown coi-workspace-1
```

### Monitoring

```bash
# Periodically check AI session output
while true; do
  coi tmux capture my-session | grep -i "error\|warning" && notify-send "Issue detected"
  sleep 300
done
```

### Unattended Tasks

```bash
# Queue multiple AI tasks to run overnight
coi shell --persistent --slot 1 &
sleep 5
coi tmux send coi-workspace-1 "refactor module A"
coi tmux send coi-workspace-1 "refactor module B"
coi tmux send coi-workspace-1 "refactor module C"
coi tmux send coi-workspace-1 "/exit"
```

## Notes

- Sessions use tmux internally
- Standard tmux commands work after attaching with `coi attach`
- Use container name (from `coi list`) to target specific sessions
- Commands are sent as-is to the AI tool's input
- Capture shows the current terminal buffer (visible output only)

---

## See Also

- [Container Operations](Container-Operations) - Full container management command reference
- [Container Lifecycle and Sessions](Container-Lifecycle-and-Sessions) - How sessions and tmux windows relate
