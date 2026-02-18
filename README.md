# Workspace

Development workspace with AI agent tools, offline MCP stack, and a curated reference library.

## Structure

| Directory | Description |
|-----------|-------------|
| [JARVIS](JARVIS/) | AI agent development — blueprints, self-reflection, chat history |
| [OfflineMPCs](OfflineMPCs/) | Self-hosted MCP stack — 11 skills, CLI tools, vector search |
| [Tools](Tools/) | Standalone utilities — voice dictation, web browsing |
| [PortableChat](PortableChat/) | Portable chat system |
| [GitHubVault](GitHubVault/) | 90+ forked repos organized by category (AI, Docs, Crypto, etc.) |

## Quick Start

```bash
# Clone with all submodules (including GitHubVault's 90 nested repos)
git clone --recursive git@github.com:CYPKNFT/Workspace.git
cd Workspace

# Set up OfflineMPCs (Python venv + indexes)
cd OfflineMPCs && bash setup.sh && cd ..

# Set up Dictation tool
cd Tools/Dictation && python3 -m venv venv && pip install -r requirements.txt && cd ../..
```

## Cross-Machine Sync

This workspace is designed to run on both macOS and Windows (RTX 4090 PC).
See [PC-CLAUDE.md](PC-CLAUDE.md) for Windows-specific setup.

```bash
# Pull latest on any machine
git pull && git submodule update --remote --merge
```
