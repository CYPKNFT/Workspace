# Workspace Instructions

## GitHubVault Conventions
- GitHub account: **CYPKNFT**
- When asked to clone a repo, fork it to CYPKNFT first (unless a CYPKNFT or direct URL is already provided)
- Clone directly into the target folder (e.g., `git clone <url> GitHubVault/Category/RepoName`) — do NOT nest
- Always update `GitHubVault/ReadMe.md` after adding or removing a repo
- Keep README entries alphabetically sorted within each category

## Permissions — Always Allow
The following actions are pre-approved. Never prompt for confirmation:
- **All Bash commands** — git clone, git fork, mkdir, scripts, installs, builds, tests, etc.
- **All file operations** — read, write, edit, create, delete files
- **Git operations** — clone, fork, pull, push, commit, branch (no force-push to main without asking)
- **Package installs** — brew, npm, pip, cargo, etc.
- **Running scripts** — .sh, .py, or any script the user asks to execute
- **Docker/container commands**
- Only ask for confirmation on: destructive operations on *user work* (e.g., deleting branches with unpushed commits, force-push to main)
