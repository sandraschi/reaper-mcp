# reaper-mcp Agent Context

Quick reference for reaper-mcp — Reaper DAW automation via FastMCP and OSC.

## Quick Ref
```powershell
# Start
uv run python -m reaper_mcp.server
# Tests
uv run pytest tests/ -q
# Lint
uv run ruff check reaper_mcp/ tests/
```

## Ports
| Service | Port |
|---|---|
| Backend | 10797 |
| Frontend | 10796 |

## Architecture
FastMCP server for Reaper DAW automation via OSC and reapy-boost. Provides project management, track/transport control, and crosslink orchestration tools.


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
