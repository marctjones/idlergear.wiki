# Container Support

**Run processes in isolated containers with resource limits.**

⭐ **NEW in v0.8.0**

## Overview

IdlerGear can run background processes in isolated containers using Podman or Docker. This provides:
- Clean, reproducible environments
- Resource constraints (memory, CPU)
- Environment isolation
- Volume mounting for workspace access

## Supported Runtimes

IdlerGear automatically detects and uses:
1. **Podman** (preferred) - Rootless containers
2. **Docker** (fallback) - If Podman not available

Both use the same API, making your commands portable.

## Commands

### Start Container

```bash
idlergear run start "pytest" \
  --container \
  --image python:3.11 \
  --name test-runner
```

**Basic options:**
- `--container`: Enable container mode
- `--image IMAGE`: Container image to use (required)
- `--name NAME`: Name for the run (optional)

### Resource Limits

```bash
idlergear run start "npm test" \
  --container \
  --image node:20 \
  --memory 2G \
  --cpus 1.5
```

**Resource options:**
- `--memory SIZE`: Memory limit (e.g., "512M", "2G")
- `--cpus NUM`: CPU limit (e.g., "0.5", "2.0")

### Environment Variables

```bash
idlergear run start "python app.py" \
  --container \
  --image python:3.11 \
  --env DEBUG=1 \
  --env DATABASE_URL=postgresql://localhost/test
```

**Multiple env vars:**
- Use `--env KEY=VALUE` multiple times
- Or pass JSON: `--env '{"DEBUG": "1", "DB": "test"}'`

### Volume Mounting

By default, the project directory is mounted to `/workspace` in the container.

Custom volumes:
```bash
idlergear run start "pytest" \
  --container \
  --image python:3.11 \
  --volume /host/data:/container/data \
  --volume /host/cache:/root/.cache
```

### Check Logs

```bash
idlergear run logs test-runner
```

Stream container output (stdout and stderr).

### Stop Container

```bash
idlergear run stop test-runner
```

Stops and removes the container.

## Use Cases

### 1. Isolated Testing

```bash
# Run tests in clean Python environment
idlergear run start "pytest tests/" \
  --container \
  --image python:3.11 \
  --name pytest-runner \
  --memory 1G

# Check test output
idlergear run logs pytest-runner
```

**Benefits:**
- No system dependency conflicts
- Reproducible environment
- Resource limits prevent runaway tests

### 2. Multi-Version Testing

```bash
# Test on Python 3.10
idlergear run start "pytest" \
  --container \
  --image python:3.10 \
  --name pytest-310

# Test on Python 3.11
idlergear run start "pytest" \
  --container \
  --image python:3.11 \
  --name pytest-311

# Test on Python 3.12
idlergear run start "pytest" \
  --container \
  --image python:3.12 \
  --name pytest-312
```

### 3. Database Integration Tests

```bash
# Start database
docker run -d --name test-db \
  -e POSTGRES_PASSWORD=test \
  postgres:15

# Run tests with database
idlergear run start "pytest tests/integration/" \
  --container \
  --image python:3.11 \
  --env DATABASE_URL=postgresql://postgres:test@host.docker.internal/test \
  --name integration-tests
```

### 4. Build Verification

```bash
# Build package in container
idlergear run start "python -m build" \
  --container \
  --image python:3.11-slim \
  --name build-check \
  --memory 512M

# Verify wheel
idlergear run start "twine check dist/*" \
  --container \
  --image python:3.11-slim \
  --name twine-check
```

### 5. Security Scanning

```bash
# Run security scan in isolated environment
idlergear run start "bandit -r src/" \
  --container \
  --image python:3.11 \
  --name security-scan
```

## Container Test Infrastructure

IdlerGear includes Containerfiles for reproducible testing:

### Install Test

`containers/test-install.Containerfile`:
```dockerfile
ARG PYTHON_VERSION=3.11
FROM python:${PYTHON_VERSION}-slim

COPY . /test/idlergear
RUN cd /test/idlergear && \
    pip install --no-cache-dir . && \
    idlergear --version
```

**Usage:**
```bash
./scripts/podman-test.sh install          # Python 3.11
./scripts/podman-test.sh install 3.12     # Python 3.12
```

### Build Test

`containers/test-build.Containerfile`:
```dockerfile
ARG PYTHON_VERSION=3.11
FROM python:${PYTHON_VERSION}-slim

RUN pip install build twine
COPY . /build/idlergear
RUN cd /build/idlergear && \
    python -m build && \
    twine check dist/*
```

**Usage:**
```bash
./scripts/podman-test.sh build           # Python 3.11
./scripts/podman-test.sh build 3.12      # Python 3.12
```

### Full Test Matrix

```bash
./scripts/podman-test.sh matrix
```

Runs install and build tests on Python 3.10, 3.11, and 3.12.

## ProcessManager API

For programmatic use:

```python
from idlergear.pm import ProcessManager

pm = ProcessManager()

# Start container
container = pm.start_container(
    image="python:3.11",
    name="test-runner",
    command="pytest tests/",
    env={"DEBUG": "1"},
    memory="1G",
    cpus="0.5",
    detach=True
)

# Get logs
logs = pm.get_container_logs("test-runner")

# Get stats
stats = pm.get_container_stats("test-runner")
# Returns: cpu_percent, memory_usage, memory_limit

# Stop container
pm.stop_container("test-runner")

# Remove container
pm.remove_container("test-runner")
```

## Integration with Runs System

Container runs are fully integrated with IdlerGear's run system:

```bash
# List all runs (including containers)
idlergear run list

# Get container run status
idlergear run status test-runner

# Stop container run
idlergear run stop test-runner
```

Metadata stored in `.idlergear/runs/{name}.json`:
```json
{
  "name": "test-runner",
  "command": "pytest",
  "use_container": true,
  "container_id": "abc123",
  "container_image": "python:3.11",
  "status": "running",
  "started_at": "2026-01-25T10:30:00"
}
```

## Resource Limits

### Memory

Format: `<number><unit>` where unit is `K`, `M`, or `G`

Examples:
- `512M` - 512 megabytes
- `2G` - 2 gigabytes
- `1024K` - 1024 kilobytes

### CPU

Format: Decimal number of CPUs

Examples:
- `0.5` - Half a CPU core
- `1.0` - One full CPU core
- `2.5` - Two and a half CPU cores

## Security Considerations

1. **Rootless Podman** (preferred): Containers run without root privileges
2. **Docker**: Requires docker group membership or root access
3. **Volume mounts**: Only project directory mounted by default
4. **Network**: Containers have network access (use `--network none` for isolation)

## Troubleshooting

### Container runtime not found

```bash
idlergear run start "cmd" --container --image python:3.11
# Error: No container runtime available
```

**Solution**: Install Podman or Docker:
```bash
# Fedora/RHEL
sudo dnf install podman

# Ubuntu/Debian
sudo apt install podman

# macOS
brew install podman
```

### Image pull failures

```bash
# Error: Failed to pull image python:3.11
```

**Solution**: Pull manually first:
```bash
podman pull python:3.11
# or
docker pull python:3.11
```

### Permission denied

```bash
# Error: permission denied while trying to connect to Docker daemon
```

**Solution**: Add user to docker group or use Podman:
```bash
# Option 1: Use Podman (rootless)
sudo dnf install podman

# Option 2: Fix Docker permissions
sudo usermod -aG docker $USER
newgrp docker
```

## Best Practices

1. **Use specific image tags**: `python:3.11` not `python:latest`
2. **Set resource limits**: Prevent runaway processes
3. **Clean up containers**: Use `idlergear run stop` when done
4. **Use Podman**: Rootless, more secure than Docker
5. **Cache images**: Pull images once, reuse for multiple runs

## See Also

- [[Process Management]] - Core process management features
- [[Background Runs]] - Non-container background processes
- [[Test Framework Integration]] - Running tests in containers
