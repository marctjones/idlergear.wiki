# Mem0 Local Setup for IdlerGear

## Yes! Mem0 Runs Locally (Open Source)

Mem0 is open source and can run locally without any API key or cloud dependency.

**⚠️ RESOURCE WARNING:** Mem0 local deployment may be resource-intensive (requires LLM + vector database). Actual CPU/memory requirements are not well documented. Consider using **cloud deployment** or **Knowledge Graph** instead for token savings on resource-constrained machines.

### Option 1: Local Deployment ⚠️

**No API key needed! (But may be heavy on resources)**

```bash
# 1. Install Mem0
pip install mem0ai

# 2. Run Mem0 locally (check their docs for local server setup)
# https://github.com/mem0ai/mem0

# 3. Configure IdlerGear to use local Mem0
cat >> .idlergear/config.toml << 'TOML'

[plugins.mem0]
enabled = true
host = "http://localhost:8000"  # Your local Mem0 server
# No api_key needed for local deployment!
TOML
```

**That's it!** No cloud, no API key, runs 100% locally. (Monitor resource usage to ensure it's practical for your machine)

### Option 2: Cloud API (Recommended) ✅

```bash
# Only if you want to use Mem0's cloud service
[plugins.mem0]
enabled = true
api_key = "m0-..."  # Get from https://app.mem0.ai
# Uses cloud: https://api.mem0.ai
```

## How the Code Works

From `src/idlergear/plugins/mem0.py`:

```python
# Lines 96-100
if self._api_key:
    self.client = Memory(api_key=self._api_key)  # Cloud
else:
    self.client = Memory(host=self._host)        # Local ✅
```

**Logic:**
- If you provide `api_key` → uses Mem0 cloud
- If you provide `host` (no api_key) → uses local Mem0 server
- Default host is cloud API, but you can override it

## Local Mem0 Setup Steps

### 1. Install Mem0

```bash
pip install mem0ai
```

### 2. Run Local Mem0 Server

Check Mem0's documentation for running their local server:
- https://github.com/mem0ai/mem0
- https://docs.mem0.ai/

Typical setup might be:
```bash
# Start local Mem0 server (check their docs for exact command)
mem0 serve --port 8000
# Or use Docker
docker run -p 8000:8000 mem0ai/mem0
```

### 3. Configure IdlerGear

```toml
# .idlergear/config.toml
[plugins.mem0]
enabled = true
host = "http://localhost:8000"
```

### 4. Verify It Works

```bash
# Should show Mem0 plugin as loaded
idlergear plugin status mem0
```

## Benefits of Local Deployment

✅ **Privacy:** All data stays on your machine
✅ **No API costs:** Free to use
✅ **Offline:** Works without internet
✅ **Fast:** No network latency
✅ **Open source:** Full control over the code

⚠️ **Drawbacks:** Resource usage (CPU, memory) not well documented, may be too heavy for laptops

## Summary

**Cloud Deployment (Recommended):**
```toml
[plugins.mem0]
enabled = true
api_key = "m0-xxx"  # From app.mem0.ai
# Uses cloud API - offloads resource usage
```

**Local Deployment (Advanced):**
```toml
[plugins.mem0]
enabled = true
host = "http://localhost:8000"
# No API key needed, but monitor resource usage ⚠️
```

The plugin automatically detects which mode based on your config!

## Local Alternative: Knowledge Graph

If you want token savings without running extra services, use **IdlerGear's Knowledge Graph** instead:

- **95-98% token savings** (similar to Mem0)
- **Embedded database** (Kuzu) - no separate server needed
- **~50-100MB** for large projects
- **Instant queries** (<40ms)

Enable with:
```python
# Populate once
idlergear_graph_populate_git(max_commits=100)
idlergear_graph_populate_code(directory="src")

# Query efficiently
idlergear_graph_query_task(task_id=278)  # 200 tokens vs 10,000
idlergear_graph_query_file(file_path="src/main.py")  # 150 tokens vs 3,000
```

See [[Knowledge Graph]] for full documentation.
