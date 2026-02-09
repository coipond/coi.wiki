## Container Management

### List Containers

```bash
# List all containers and sessions
coi list --all

# Machine-readable JSON output (for programmatic use)
coi list --format=json
coi list --all --format=json

# Output shows container mode:
#   coi-abc12345-1 (ephemeral)   - will be deleted on exit
#   coi-abc12345-2 (persistent)  - will be kept for reuse
```

### Kill Containers

```bash
# Kill specific container (stop and delete)
coi kill <container-name>

# Kill multiple containers
coi kill <container1> <container2>

# Kill all containers (with confirmation)
coi kill --all

# Kill all without confirmation
coi kill --all --force
```

### Clean Up

```bash
# Clean up stopped/orphaned containers
coi clean

# Skip confirmation
coi clean --force
```

## Advanced Container Operations

Low-level container commands for advanced use cases and automation.

### Launch Containers

```bash
# Launch a new container
coi container launch coi my-container

# Launch ephemeral container (auto-delete on stop)
coi container launch coi my-container --ephemeral
```

### Start/Stop/Delete

```bash
# Start container
coi container start my-container

# Stop container
coi container stop my-container

# Force stop
coi container stop my-container --force

# Delete container
coi container delete my-container

# Force delete
coi container delete my-container --force
```

### Execute Commands

```bash
# Execute command in container
coi container exec my-container -- ls -la /workspace

# With user, environment, and working directory
coi container exec my-container --user 1000 --env FOO=bar --cwd /workspace -- npm test

# Capture output in JSON format
coi container exec my-container --capture -- echo "hello"

# Capture output in raw format (for scripting)
coi container exec my-container --capture --format=raw -- pwd
```

### Check Status

```bash
# Check if container exists
coi container exists my-container

# Check if container is running
coi container running my-container
```

### Mount Directories

```bash
# Mount directory into container
coi container mount my-container workspace /home/user/project /workspace --shift
```

## Use Cases

- **Automation** - Script container operations for CI/CD
- **Debugging** - Direct container access for troubleshooting
- **Custom workflows** - Build specialized container workflows
- **Testing** - Create test environments programmatically
