# claude-plugins

Personal Claude Code plugin catalogue.

---

## Plugins

### `openclaw-mechanic`

A Claude Code skill that acts as a structured mechanic for [OpenClaw](https://openclaw.ai/) when it breaks. Runs a 7-phase diagnostic and repair workflow, searches online for version-specific issues, auto-applies safe fixes, and logs every action to a file so you can trace exactly what was done and why.

**Handles all install types:** npm global, git clone, and Docker (including Docker Desktop for Mac).

#### What it does

When you invoke `/openclaw-mechanic`, Claude will:

1. **Open a log session** — every action, finding, and decision is timestamped and appended to `~/.openclaw/mechanic-log.md`
2. **Detect your install type** — npm global, git clone, or Docker container/image
3. **Get the running version** — including fallbacks for Docker-only installs
4. **Search for known issues** — two parallel web searches targeting your exact version and the symptoms you describe; checks GitHub issues and official docs
5. **Run built-in diagnostics** — `openclaw doctor`, `openclaw status`, `openclaw health`; for Docker installs, these run inside the container via `docker exec`
6. **Check compatibility** — Node.js version for npm/git installs; Docker Desktop health and resource limits for container installs
7. **Triage and repair** — safe/reversible fixes are applied automatically; anything destructive (reinstalls, config edits, container recreation, Node upgrades) is presented as a numbered plan that waits for your go-ahead

**Privacy:** the skill never reads or lists the contents of `~/.openclaw/workspace/` — that's your agent's working directory and stays private.

#### Auto-fixed without asking

| Problem | Fix |
|---|---|
| `openclaw doctor` reports repairable config issues | `openclaw doctor --repair` (backup created first) |
| Service not running | `openclaw start` |
| npm cache corruption | `npm cache clean --force` |
| npm EACCES / permission denied | npm prefix migration to `~/.npm-global` |
| Docker container stopped | `docker start <container>` |
| Docker container in crash loop | `docker restart <container>` (one attempt) |
| Docker disk usage critical | `docker system prune -f` (volumes untouched) |

#### Requires your approval before running

- Full reinstall (`npm install -g openclaw@latest`)
- Direct config edits (`~/.openclaw/openclaw.json`)
- Node.js version changes
- Docker image pull + container recreation
- Host-side volume permission fixes (`chown`)

#### Usage

```
/openclaw-mechanic
/openclaw-mechanic service won't start after update
/openclaw-mechanic sharp build error on install
/openclaw-mechanic docker container keeps restarting
```

Passing a description of the issue focuses the online search and skips irrelevant diagnostic branches.

#### Log format

Every session appends to `~/.openclaw/mechanic-log.md`:

```markdown
---
## Session: 2026-04-16T09:42:11Z
**Arguments:** service keeps crashing after update
**Status:** STARTED

### 2026-04-16T09:42:13Z — Version Detection
openclaw --version → 2026.3.2

### 2026-04-16T09:42:15Z — Online Search
GitHub #312 (OPEN): "service exits on startup with SIGABRT on Node 22" — affects 2026.3.x
workaround: upgrade to Node 24

### 2026-04-16T09:42:19Z — Auto-Fix: openclaw doctor --repair
ran: openclaw doctor --repair
result: backup created at ~/.openclaw/backups/2026-04-16T09:42:19Z.bak — config repaired

### 2026-04-16T09:42:21Z — Session Complete
**Issues found:** 2
**Auto-fixed:** openclaw doctor --repair
**Pending user action:** Node.js upgrade to v24
**Final status:** PARTIAL
```

## Contributing / feedback

Open an issue or PR. If you hit an OpenClaw failure mode that the mechanic doesn't handle well, a log snippet from `~/.openclaw/mechanic-log.md` is the most useful thing to include.
