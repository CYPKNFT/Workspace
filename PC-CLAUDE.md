# Workspace Instructions — Windows PC

> This is a mirror of the Mac Workspace, copied via SSD for GPU-accelerated work.
> The canonical copy lives on the Mac. This PC has an RTX 4090 + 128GB RAM.

## Platform: Windows PC
- **GPU:** NVIDIA RTX 4090 (24GB VRAM)
- **RAM:** 128GB
- **OS:** Windows
- **Shell:** PowerShell
- **Python:** Use `.venv\Scripts\Activate.ps1` (not `source .venv/bin/activate`)

## Paths — Windows equivalents
Mac paths in code/docs use forward slashes and `/Users/lucassaintlaurent/Desktop/Workspace/`.
On this PC, the Workspace root is wherever you copied it (e.g., `C:\Workspace\` or `D:\Workspace\`).
Adjust paths accordingly — the internal structure is identical.

## GitHubVault Conventions
- GitHub account: **CYPKNFT**
- When asked to clone a repo, fork it to CYPKNFT first (unless a CYPKNFT or direct URL is already provided)
- Clone directly into the target folder (e.g., `git clone <url> GitHubVault\Category\RepoName`) — do NOT nest
- Always update `GitHubVault\ReadMe.md` after adding or removing a repo
- Keep README entries alphabetically sorted within each category

## Permissions — Always Allow
The following actions are pre-approved. Never prompt for confirmation:
- **All PowerShell/cmd commands** — git clone, git fork, mkdir, scripts, installs, builds, tests, etc.
- **All file operations** — read, write, edit, create, delete files
- **Git operations** — clone, fork, pull, push, commit, branch (no force-push to main without asking)
- **Package installs** — winget, npm, pip, cargo, etc.
- **Running scripts** — .ps1, .py, .bat, or any script the user asks to execute
- **Docker/container commands**
- Only ask for confirmation on: destructive operations on *user work* (e.g., deleting branches with unpushed commits, force-push to main)

## Chat History Sync
Chat history lives in `ClaudeChatHistory/` inside the workspace. On the Mac, a symlink redirects `~/.claude/projects/` to the workspace. On the PC, set this env var so Claude Code stores everything there natively — no symlink needed:

```powershell
# Add to your PowerShell profile ($PROFILE):
$env:CLAUDE_CONFIG_DIR = "F:\Workspace\ClaudeChatHistory"
```

Or run once to persist it system-wide:
```powershell
[Environment]::SetEnvironmentVariable("CLAUDE_CONFIG_DIR", "F:\Workspace\ClaudeChatHistory", "User")
```

This tells Claude Code to use `ClaudeChatHistory/` as its data directory instead of `~/.claude/`.

## OfflineMPCs — GPU Setup
The primary reason this Workspace is on the PC is GPU-accelerated vector embedding.

### First-time setup
```powershell
cd GitHubVault\OfflineMPCs
.\setup-pc.ps1
```
This installs VS Code extensions, creates a Python venv with CUDA-enabled ChromaDB,
and builds the vector index (~5-10 min on 4090 vs hours on Mac CPU).

### Key differences from Mac
| What | Mac | Windows PC |
|---|---|---|
| Python venv activate | `source .venv/bin/activate` | `.venv\Scripts\Activate.ps1` |
| Package manager | `brew install` | `winget install` |
| Shell scripts | `./start.sh` | `.\start.ps1` |
| ONNX Runtime | CPU only (onnxruntime) | GPU (onnxruntime-gpu + CUDA) |
| Path separator | `/` | `\` |

### Tools that work identically on both platforms
All Python tools work the same once the venv is activated:
```powershell
.venv\Scripts\Activate.ps1
python tools\index-docs search "middleware auth" --fts    # Keyword search
python tools\index-docs search "how to handle auth" --vec  # Semantic search (GPU-fast)
python tools\search web "python sqlite tutorial"           # Web search
python tools\pm issue list                                 # Project management
python tools\msg read general                              # Agent messaging
```

The bash tool (`tools\db`) needs to run differently on Windows:
```powershell
# Instead of: ./tools/db query "SELECT ..."
# Use the underlying tools directly:
duckdb -c "SELECT * FROM 'data.csv' LIMIT 10"
sqlite3 -header -column data\projects.db "SELECT * FROM issues"
```

### After building the vector index
Copy `data\chromadb\` back to the Mac via SSD, or just keep working here.
