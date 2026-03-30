Advanced image operations for creating and managing custom COI images.

## List Images

```bash
# List COI images
coi image list

# List all local images
coi image list --all

# Filter by prefix
coi image list --prefix claudeyard-

# JSON output
coi image list --format json
```

## Publish Containers as Images

Convert a container into a reusable image:

```bash
# Publish container as image
coi image publish my-container my-custom-image

# With description
coi image publish my-container my-custom-image --description "Custom build with Python 3.11"

# Skip compression for faster publishing
coi image publish my-container my-custom-image --compression none

# Create image from container with installed tools
coi image publish coi-workspace-1 coi-rust --description "COI with Rust toolchain"
```

## Delete Images

```bash
# Delete specific image
coi image delete my-custom-image

# Delete old image
coi image delete my-old-image
```

## Check Image Existence

```bash
# Check if image exists
coi image exists coi

# Use in scripts
if coi image exists my-custom-image; then
  echo "Image exists"
fi
```

## Clean Up Old Versions

```bash
# Keep only 3 most recent versions, delete older ones
coi image cleanup claudeyard-node-42- --keep 3

# Clean up all old images (keep latest only)
coi image cleanup my-project- --keep 1
```

## Creating Custom Images

### Workflow 1: Install Tools in Container

```bash
# Start a session and install tools
coi shell --persistent

# Inside container: install your tools
sudo apt update
sudo apt install -y rust-all python3.11 golang
cargo install ripgrep
exit

# Publish the container as an image
coi image publish coi-workspace-1 coi-dev-full

# Use the custom image
coi shell --image coi-dev-full
```

### Workflow 2: Build Script

Create a build script (`build-custom.sh`):

```bash
#!/bin/bash
apt update
apt install -y your-tools
pip install your-packages
# ... more setup
```

Then:

```bash
# Build custom image using the script
coi build custom my-custom-image --script build-custom.sh

# Use it
coi shell --image my-custom-image
```

## Use Cases

### Team Images

Create standardized images for your team:

```bash
# Create team image with specific tools
coi shell --persistent
# Install team tools...
exit
coi image publish coi-workspace-1 team-nodejs-2024

# Team members use it
coi shell --image team-nodejs-2024
```

### Project-Specific Images

```bash
# Create image per project with dependencies pre-installed
coi image publish project-container myapp-v1.0
```

### Version Management

```bash
# Keep multiple versions
coi image publish coi-workspace-1 myproject-v1.0
coi image publish coi-workspace-1 myproject-v1.1

# Clean up old versions, keep last 3
coi image cleanup myproject- --keep 3
```

## Image Compression

By default, Incus compresses images with gzip when publishing. Use `--compression` to control the algorithm:

```bash
# Skip compression entirely (fastest, larger images — good for iteration)
coi build --compression none
coi build custom my-image --script setup.sh --compression none
coi image publish my-container my-image --compression none

# Use xz for high compression ratio (slowest, smallest images — good for distribution)
coi build --compression xz
```

**Available values:** `none`, `gzip` (default), `xz`, or any algorithm supported by Incus. The value is passed directly to `incus publish --compression`.

## Notes

- Images are stored locally in Incus
- Publishing an image captures the complete container state
- Custom images can be used with `--image` flag
- Image cleanup helps manage disk space
- Use descriptive names and versions for easy identification
