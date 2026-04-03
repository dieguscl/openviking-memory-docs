# OpenViking Hierarchical Memory for Claude Code

A production setup for giving Claude Code persistent, searchable memory across your entire codebase, notes, and documentation using [OpenViking](https://github.com/volcengine/OpenViking) (ByteDance's hierarchical context database).

## What This Does

Claude Code starts every conversation with zero context. This system indexes your local directories into a hierarchical memory store that Claude Code can search via MCP tools. Instead of dumping entire files into context, OpenViking returns tiered summaries (L0 abstract -> L1 overview -> L2 full content), reducing token usage by up to 91%.

```
~/diegus-drawer/     ->  viking://resources/obsidian/     (109 docs)
~/transpara/*        ->  viking://resources/transpara/    (1000 docs)  
~/projects/*         ->  viking://resources/projects/     (867 docs)
                              |
                              v
                     OpenViking (Context DB)
                     - L0: 1-2 sentence abstracts
                     - L1: structural overviews
                     - L2: full chunked content
                              |
                              v
                     MCP Server (stdio)
                     - memory_search()
                     - memory_list()
                     - memory_status()
                              |
                              v
                     Claude Code queries via tools
```

## Architecture

### Components

| Component | Role | Location |
|-----------|------|----------|
| **OpenViking** | Hierarchical context DB with `viking://` URIs | `memory/data/` |
| **Sync script** | Incremental change detection + ingestion | `memory/sync.py` |
| **MCP server** | Exposes memory tools to Claude Code | `memory/mcp_server.py` |
| **Config** | Source paths, extensions, excludes | `memory/config.py` |
| **Cron job** | Runs sync every 15 minutes | `memory/cron_sync.sh` |

### Models (Google AI)

| Role | Model | Purpose |
|------|-------|---------|
| LLM | `gemini-3.1-flash-lite-preview` | Generates L0/L1 summaries |
| Embeddings | `gemini-embedding-001` | Vector search (768 dimensions) |

### Data Flow

```
1. Cron triggers sync.py every 15 min
2. sync.py walks source directories, computes SHA-256 hashes
3. Compares against previous state (sync_state.json)
4. New files:     add_resource(path=file, to=viking_uri)
   Changed files: write(uri, new_content)
   Deleted files: rm(uri)
5. OpenViking processes files asynchronously:
   - Parses content (Markdown, code, YAML, etc.)
   - Generates embeddings via Gemini
   - Creates L0/L1 summaries via Gemini
   - Stores in AGFS filesystem + LanceDB vector index
6. Claude Code queries via MCP -> OpenViking recursive retrieval
```

## Setup Guide

### Prerequisites

- Python 3.10+
- Go 1.22+ (for OpenViking's AGFS native extension)
- GCC 9+ (C++ compiler for native extension)
- Google AI API key (paid tier recommended for >20 files)

### 1. Install Dependencies

```bash
pip install openviking google-genai mcp python-dotenv
```

### 2. Create OpenViking Config

Create `~/.openviking/ov.conf`:

```json
{
    "storage": {
        "workspace": "/path/to/your/project/memory/data"
    },
    "log": {
        "level": "INFO",
        "output": "stdout"
    },
    "embedding": {
        "dense": {
            "provider": "gemini",
            "api_key": "YOUR_GOOGLE_API_KEY",
            "model": "gemini-embedding-001",
            "dimension": 768
        },
        "max_concurrent": 10
    },
    "vlm": {
        "provider": "litellm",
        "model": "gemini/gemini-3.1-flash-lite-preview",
        "api_key": "YOUR_GOOGLE_API_KEY",
        "max_concurrent": 50
    }
}
```

### 3. Register MCP Server

Create `.mcp.json` in your project root:

```json
{
    "mcpServers": {
        "viking-memory": {
            "command": "/path/to/.venv/bin/python",
            "args": ["/path/to/memory/mcp_server.py"],
            "env": {
                "GOOGLE_API_KEY": "YOUR_KEY"
            }
        }
    }
}
```

### 4. Run Initial Sync

```bash
python -m memory.sync
```

### 5. Install Cron Job

```bash
(crontab -l 2>/dev/null; echo "*/15 * * * * /path/to/memory/cron_sync.sh") | crontab -
```

### 6. Add to CLAUDE.md

```markdown
## Memory System

Use the viking-memory MCP tools to look up project context before reading files directly:
- `memory_search(query, directory?)` -- hierarchical search across all indexed repos and notes
- `memory_list(directory?)` -- browse available knowledge by directory
- `memory_status()` -- check sync health and file counts
```

## Usage Guide

### MCP Tools Available

#### `memory_search(query, directory?)`

Searches across all indexed content using recursive directory retrieval. Returns L0 abstracts for all results and L1 overviews for the top 3.

```
# Search everything
memory_search("kubernetes cluster recovery")

# Scope to a specific source
memory_search("build process", "viking://resources/transpara")

# Scope to a specific project
memory_search("authentication flow", "viking://resources/projects")
```

#### `memory_list(directory?)`

Lists subdirectories with their L0 one-line summaries. Use to browse before searching.

```
# List top-level sources
memory_list("viking://resources")

# Browse a specific source
memory_list("viking://resources/transpara")
```

#### `memory_status()`

Returns sync state, OpenViking health, and source directory status.

---

## Good Usage Patterns

### 1. Search Before Reading Files

**Good:** Ask memory first, then read specific files.

```
User: "How does the payment system work?"

Claude: [calls memory_search("payment processing flow")]
  -> Finds viking://resources/projects/ecommerce--payments--handler.py
  -> Reads the L1 overview (key functions, data flow)
  -> Only reads the full file if the overview isn't enough
```

**Why it's good:** Saves tokens. The L0/L1 summary might be all Claude needs. If not, it knows exactly which file to read instead of scanning the whole project.

### 2. Scope Searches to Relevant Sources

**Good:** Use the `directory` parameter to narrow search scope.

```
memory_search("database migration", "viking://resources/transpara")
```

**Why it's good:** Faster results, fewer false positives. If you know the answer is in a specific repo, scope it.

### 3. Browse Before Deep-Diving

**Good:** Use `memory_list` to understand structure, then `memory_search` for details.

```
memory_list("viking://resources/transpara")
  -> Shows all 1000 transpara entries with summaries
  -> User spots the relevant repo
memory_search("helm chart values", "viking://resources/transpara/deployment--...")
```

### 4. Cross-Repository Discovery

**Good:** Search across ALL sources to find connections.

```
memory_search("keycloak authentication")
  -> Finds results in transpara (tinstaller keycloak setup)
  -> Finds results in obsidian (architecture notes)
  -> Finds results in projects (custom auth integration)
```

**Why it's good:** Discovers relationships between code, docs, and notes that you might not remember.

### 5. Use Memory at Task Start

**Good:** Query memory before starting any non-trivial task.

```
User: "Add a new API endpoint for user preferences"

Claude: [calls memory_search("user preferences API endpoint")]
  -> Finds existing patterns, conventions, related code
  -> Implements consistently with what already exists
```

---

## Bad Usage Patterns (Anti-Patterns)

### 1. Using Memory Instead of Reading Current Files

**Bad:** Trusting memory content for implementation details.

```
Claude: memory_search("database schema") 
  -> Gets L1 overview from 2 weeks ago
  -> Implements based on stale schema
  -> Schema was migrated yesterday
```

**Why it's bad:** Memory is indexed periodically (every 15 min). For implementation, always read the actual file. Use memory for *discovery* (finding which files to read), not as a substitute for reading them.

### 2. Searching with Vague Queries

**Bad:**

```
memory_search("the thing")
memory_search("code")
memory_search("fix")
```

**Good:**

```
memory_search("WebSocket reconnection logic")
memory_search("tinstaller helm chart deployment")
memory_search("FastAPI authentication middleware")
```

**Why it's bad:** Vague queries return irrelevant results. Be specific about what you're looking for.

### 3. Ignoring the Score

**Bad:** Treating all results as equally relevant.

```
Results:
  viking://resources/.../auth.py (score: 0.72)   <- highly relevant
  viking://resources/.../utils.py (score: 0.48)   <- probably not what you want
```

**Why it's bad:** Scores below 0.55 are usually noise. Focus on high-scoring results.

### 4. Searching When You Know the File Path

**Bad:**

```
memory_search("README for tinstaller")
```

**Good:**

```
# Just read the file directly
Read ~/transpara/tinstaller/README.md
```

**Why it's bad:** If you already know where the file is, reading it directly is faster and more accurate than searching memory.

### 5. Not Scoping Searches

**Bad:** Searching everything when you know the domain.

```
memory_search("kubernetes pod restart policy")
# Returns results from obsidian notes, old project configs, etc.
```

**Good:**

```
memory_search("kubernetes pod restart policy", "viking://resources/transpara")
```

### 6. Relying on Memory for Real-Time State

**Bad:**

```
memory_search("current deployment version")
memory_search("latest git commit")
```

**Why it's bad:** Memory is a snapshot. For current state, use `git log`, `kubectl`, or read files directly.

---

## How the Hierarchy Works

OpenViking organizes content in three levels:

### L0 -- Abstract (~100 tokens)

A 1-2 sentence summary. Used for directory-level browsing.

```
"This directory contains the Kubernetes deployment manifests for the 
tinstaller service, including Helm charts and ConfigMap templates."
```

### L1 -- Overview (~2000 tokens)

Key sections, function signatures, structural outline.

```
"# tinstaller Deployment
- Chart.yaml: version 0.217.2, appVersion 1.0.0
- values.yaml: 12 configurable parameters (replicas, image, resources...)
- templates/: deployment.yaml, service.yaml, configmap.yaml
- Key functions: installK3s(), installControlPlane(), installWorker()"
```

### L2 -- Full Content

Chunked full text with embeddings. Only loaded when L0/L1 aren't sufficient.

### Query Flow

```
Search "tinstaller helm values"
  1. Check L0 across all directories -> narrow to deployment/
  2. Check L1 in deployment/ -> find values.yaml overview
  3. Return L1 (enough detail) OR load L2 chunks if needed
  
Result: ~500 tokens instead of 15,000 from reading all files
```

---

## Sync Script Details

### What Gets Indexed

**Extensions:** `.py`, `.ts`, `.tsx`, `.js`, `.go`, `.sh`, `.yaml`, `.yml`, `.toml`, `.json`, `.md`, `.txt`, `.rst`

**Excluded directories:** `.git`, `node_modules`, `.venv`, `__pycache__`, `dist`, `build`, `.next`, `.nuxt`, `target`, `.claude`, `.omc`

### How Incremental Sync Works

1. Walk all source directories, collect file paths matching extensions
2. Compute SHA-256 hash of each file
3. Compare against `sync_state.json` (previous hashes)
4. Classify each file as: **added**, **changed**, or **deleted**
5. Added files: `client.add_resource(path=file, to=viking_uri)`
6. Changed files: `client.write(uri, new_content)`
7. Deleted files: `client.rm(uri)`
8. Save new state to `sync_state.json`

### URI Mapping

Local paths are mapped to `viking://` URIs with flattened separators:

```
~/transpara/tinstaller/cmd/install.go
  -> viking://resources/transpara/cmd--install.go

~/diegus-drawer/1 - Projects/Notes.md
  -> viking://resources/obsidian/1 - Projects--Notes.md
```

The `--` separator is used because OpenViking's `to=` parameter requires single-level URIs (nested paths would need pre-created parent directories).

---

## Troubleshooting

### MCP Server Won't Connect

```
Failed to reconnect to viking-memory
```

**Fix:** Check that the Python path in `.mcp.json` is correct and the `memory` package is importable:

```bash
/path/to/.venv/bin/python -c "from memory.config import SOURCES; print(SOURCES)"
```

The MCP server adds the project root to `sys.path` automatically, but the venv must have all dependencies installed.

### Search Returns No Results

1. Check if sync has run: `memory_status()`
2. Verify data exists: `du -sh memory/data/`
3. Check for API key issues in `~/.openviking/ov.conf`
4. Embeddings are processed asynchronously -- wait 2 minutes after sync

### Rate Limit Errors (429)

```
You exceeded your current quota
```

**Fix:** Upgrade to Google AI paid tier at https://aistudio.google.com/. Free tier allows only ~20 LLM requests/day, which is insufficient for bulk indexing. Paid tier costs ~$0.01/day for maintenance.

### Exit Code 144

OpenViking's Go subprocess (AGFS) sends SIGUSR1 on shutdown, which propagates as exit code 144 (128+16). **This is harmless** -- the sync completes successfully before the signal. Check `sync_state.json` to verify.

### Stale Search Results

Memory is only as fresh as the last sync (every 15 min via cron). For real-time data, read files directly. Run a manual sync with:

```bash
python -m memory.sync
```

---

## Cost Estimates (Google AI Paid Tier)

| Operation | Cost |
|-----------|------|
| Initial index (4500 files) | ~$0.10 |
| Daily incremental sync | ~$0.01 |
| Embedding generation | $0.00 (free tier sufficient for embeddings) |
| Monthly maintenance | ~$0.30 |

Costs are dominated by LLM calls for L0/L1 summary generation. Embeddings are significantly cheaper. Incremental sync only processes changed files, keeping daily costs minimal.

---

## File Reference

```
memory/
├── config.py            # Source paths, extensions, excludes
├── sync.py              # Incremental sync (change detection + ingestion)
├── mcp_server.py        # MCP server (memory_search, memory_list, memory_status)
├── viking_config.json   # OpenViking model config (gitignored - contains API key)
├── cron_sync.sh         # Cron wrapper script
├── sync_state.json      # File hash state (gitignored)
└── data/                # OpenViking workspace (gitignored, ~176MB indexed)
```

## License

MIT
