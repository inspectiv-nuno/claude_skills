---
name: openclaw-mechanic
description: >
  This skill should be used when the user invokes /openclaw-mechanic, asks to
  "diagnose openclaw", "fix openclaw", "repair openclaw", "openclaw is broken",
  "openclaw not working", "openclaw won't start", "openclaw crashed", "openclaw
  permission error", "openclaw update failed", or mentions any error message or
  broken behavior in their OpenClaw installation. Runs a structured diagnostic
  and auto-repair workflow for the OpenClaw self-hosted AI assistant framework.
argument-hint: [description of issue or error message]
allowed-tools: Bash, Read, WebSearch, WebFetch
version: 0.1.0
---

# OpenClaw Mechanic

Diagnose and repair OpenClaw installations. OpenClaw is a self-hosted personal AI assistant framework, typically installed via `npm install -g openclaw`, deployable as a git clone, or run as a Docker container (Docker Desktop for Mac is a common platform).

**Privacy constraint — strictly enforced throughout all phases:** Never read, list (`ls`), `cat`, or otherwise inspect the contents of `~/.openclaw/workspace/` under any circumstances. When workspace issues are suspected, check only existence (`test -d`) and permissions (`stat`). Log all workspace-related skips as "skipping inspection per privacy policy."

**Logging constraint:** Append every action, finding, command run, and decision to `~/.openclaw/mechanic-log.md` with ISO 8601 timestamps. The log is append-only and Markdown-formatted.

---

## Phase 0 — Open Log Session

Before any other work, open the log session:

```bash
mkdir -p ~/.openclaw
TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
cat >> ~/.openclaw/mechanic-log.md << LOGENTRY

---
## Session: ${TIMESTAMP}
**Arguments:** $ARGUMENTS
**Status:** STARTED
LOGENTRY
```

Log the `$ARGUMENTS` value verbatim. If `$ARGUMENTS` is empty, log "no symptom description provided — running full diagnostic."

Use this format for every subsequent log entry:

```
### <ISO8601Z> — <Step Name>
<finding, command run, or decision>
<result or output summary>
```

---

## Phase 1 — Detect Install Type

Run detection probes in parallel:

```bash
which openclaw 2>/dev/null
which -a openclaw 2>/dev/null
npm list -g openclaw 2>/dev/null
docker info 2>/dev/null | head -5
docker ps -a --filter name=openclaw --format '{{.Names}}\t{{.Status}}\t{{.Image}}' 2>/dev/null
docker images --filter reference='*openclaw*' --format '{{.Repository}}:{{.Tag}}' 2>/dev/null
```

If `which openclaw` returned a path, check for a git install:

```bash
BINARY_DIR=$(dirname "$(which openclaw)")
ls "${BINARY_DIR}/../.git" 2>/dev/null && echo "git-clone" || echo "not-git"
```

Classify the install as one of:
- **npm-global** — found in `npm list -g` and/or no `.git` in install dir
- **git-clone** — `.git` directory present adjacent to the binary
- **docker** — openclaw container or image found via `docker ps -a` or `docker images`; no local npm binary required
- **unknown** — none of the above matched

A single install may be **both** docker and npm-global (CLI wrapper + container backend). If so, classify as **docker** and note the npm wrapper.

If `which -a openclaw` returns more than one path, warn the user about PATH ambiguity and proceed with the first resolved binary.

If docker is detected, note whether Docker Desktop itself is healthy:
```bash
docker info 2>&1 | grep -E "Server Version|ERROR|Cannot connect"
```
If `docker info` fails entirely, log "Docker Desktop is not running or not installed — cannot diagnose docker-based openclaw" and fall back to non-docker detection.

If unknown, check whether `~/.openclaw/` exists:
```bash
test -d ~/.openclaw && echo "config dir exists" || echo "config dir absent"
```

Also check common docker-compose locations:
```bash
test -f ~/.openclaw/docker-compose.yml && echo "compose file found" || true
test -f ~/openclaw/docker-compose.yml && echo "compose file found" || true
```

If all probes return nothing: log "openclaw does not appear to be installed", present install options (npm or docker), and stop.

Log the classification, binary path, npm list output, and container/image list.

---

## Phase 2 — Get Version

```bash
openclaw --version 2>&1
```

If that fails or is not on PATH, try fallbacks in order:

```bash
npx openclaw --version 2>&1
~/.openclaw/bin/openclaw --version 2>&1
```

**Docker fallback:** If install type is docker, get the version from the running container or image:

```bash
# From running container (preferred — reflects actual running code)
CONTAINER=$(docker ps --filter name=openclaw --format '{{.Names}}' | head -1)
docker exec "$CONTAINER" openclaw --version 2>&1

# From image tag if no container is running
docker images --filter reference='*openclaw*' --format '{{.Repository}}:{{.Tag}}' 2>/dev/null
```

Log the exact version string and its source (binary, container exec, or image tag). If no version can be obtained after all fallbacks, log "version unknown" and continue — do not abort.

---

## Phase 3 — Search for Known Issues

Extract error keywords from `$ARGUMENTS` (if any). Construct search queries using the detected version and keywords.

Run two WebSearches in parallel:
1. `site:github.com openclaw <version> <keywords>` — surface GitHub issues
2. `openclaw <version> <keywords> fix` — general troubleshooting results

For any GitHub issue or pull request pages that look relevant, use WebFetch to retrieve the page and extract:
- Issue status (open/closed)
- Affected version range
- Any workarounds or fixes mentioned in comments

Log each finding: issue number, title, status, affected versions, and actionable workaround.

If WebSearch fails or times out, log "online search unavailable — proceeding with local diagnostics" and move directly to Phase 4. Do not block or retry.

---

## Phase 4 — Run Built-in Diagnostics

### Non-docker installs

Run these commands sequentially (all non-destructive):

```bash
openclaw doctor 2>&1
```

Wait for output. If `openclaw doctor` has not returned any output after approximately 30 seconds, treat this as a blocking error: log "openclaw doctor appears to be hanging — recommend killing the process (Ctrl+C or kill <PID>)", set final status to ESCALATED, and stop further auto-remediation.

Then:

```bash
openclaw status 2>&1
openclaw health 2>&1
```

Safe log file to read if detailed runtime errors are needed:
```bash
tail -n 100 ~/.openclaw/logs/openclaw.log 2>/dev/null
```

### Docker installs

First, determine container state:

```bash
CONTAINER=$(docker ps -a --filter name=openclaw --format '{{.Names}}\t{{.Status}}' | head -5)
echo "$CONTAINER"
```

Container states and their meaning:
- `Up N minutes` — running normally; proceed with exec-based diagnostics
- `Exited (N) ...` — stopped; check logs for crash reason before restarting
- `Restarting` — crash loop; check logs immediately
- `Created` — never started; treat as stopped

If the container is running, exec the same diagnostic commands:

```bash
CONTAINER_NAME=$(docker ps --filter name=openclaw --format '{{.Names}}' | head -1)
docker exec "$CONTAINER_NAME" openclaw doctor 2>&1
docker exec "$CONTAINER_NAME" openclaw status 2>&1
docker exec "$CONTAINER_NAME" openclaw health 2>&1
```

If container is stopped or in a crash loop, read logs instead:

```bash
CONTAINER_NAME=$(docker ps -a --filter name=openclaw --format '{{.Names}}' | head -1)
docker logs --tail 150 "$CONTAINER_NAME" 2>&1
```

Also check volume mounts to understand where config and workspace live on the host:

```bash
docker inspect "$CONTAINER_NAME" --format '{{json .Mounts}}' 2>/dev/null | \
  python3 -c "import sys,json; [print(m['Type'], m.get('Source',''), '->', m['Destination']) for m in json.load(sys.stdin)]"
```

This is the safe way to identify the host-side workspace path without reading its contents. Log the mount table but never follow source paths into workspace directories.

Check Docker Desktop resource health (macOS):
```bash
docker system df 2>/dev/null
docker info 2>/dev/null | grep -E "Total Memory|CPUs|Docker Root Dir"
```

### All install types

If a command returns "command not found" or similar, log and skip it.

For all output received, categorize each line:
- **ERROR** — blocking issue requiring action
- **WARN** — degraded but functional
- **INFO** — informational, no action needed

Log the full categorized output. Use these categorizations to build the triage list in Phase 6.

Never read, list, or access the workspace directory (host-side or container-side) — log "skipping workspace inspection per privacy policy" if workspace is implicated in an error.

---

## Phase 5 — Check Node.js Compatibility

**Skip this phase for docker installs** — Node.js runs inside the container; the host version is irrelevant. Log "docker install — Node.js version managed by container image, skipping host Node check."

For non-docker installs:

```bash
node --version 2>&1
```

Compatibility matrix:
- Node < 22.16 — **incompatible**: service will not run correctly; syntax errors or dependency failures expected
- Node 22.16–23.x — **supported**: minor issues possible
- Node 24+ — **recommended**

Log the detected version and its compatibility tier. If incompatible, flag for Phase 6 remediation but do not change the Node.js version without explicit user approval.

---

## Phase 6 — Triage and Remediate

After phases 1–5, build a triage list in this format:

```
ISSUE: <description>
SEVERITY: critical | warning | info
AUTO-FIX: yes | no
FIX: <command or action>
```

### Auto-apply without asking (safe and reversible)

Execute these immediately if the corresponding issue is present:

**Non-docker:**

| Issue | Fix Command |
|---|---|
| `openclaw doctor` reports repairable issues | `openclaw doctor --repair` (auto-creates backup at `~/.openclaw/backups/`) |
| Service not running | `openclaw start` |
| npm cache corruption (`EINTEGRITY`, checksum errors) | `npm cache clean --force` |
| npm EACCES / permission denied on global install | `npm config set prefix ~/.npm-global` then advise adding `~/.npm-global/bin` to `$PATH` in shell rc |

**Docker:**

| Issue | Fix Command |
|---|---|
| Container stopped (clean exit) | `docker start <container_name>` |
| Container in crash loop | `docker restart <container_name>` (one attempt; if it crashes again, escalate) |
| `docker exec openclaw doctor` reports repairable issues | `docker exec <container_name> openclaw doctor --repair` |
| Docker system disk usage critical (`docker system df` shows >90%) | `docker system prune -f` (removes stopped containers, dangling images — **not** openclaw volumes) |

After each auto-fix, re-run the relevant diagnostic command to confirm resolution. Log the before/after result.

If `openclaw doctor --repair` itself fails (e.g., disk full, permission denied on config dir), do not retry. Log the failure and fall through to the approval-required path. Load `references/common-fixes.md` section 4 for manual repair steps.

### Present plan and wait for explicit approval

For any of the following, construct a numbered plan and wait for the user to respond "go" (or specify which steps to skip) before proceeding:

**Non-docker:**
- Full reinstall: `npm install -g openclaw@latest`
- Any direct edits to `~/.openclaw/openclaw.json`
- Node.js version changes (via nvm, fnm, Homebrew, or system package manager)
- Any operation on `~/.openclaw/workspace/` (existence check is fine; anything else requires approval)
- `git pull` on a git-clone install that has local uncommitted changes

**Docker:**
- Pulling a new image: `docker pull openclaw/openclaw:latest`
- Recreating the container (required after image update): `docker rm <container_name>` + `docker run ...`
- Editing docker-compose.yml
- Any `docker exec` command that modifies container state beyond doctor --repair
- Fixing volume mount permission issues on the host (involves `chown` on host paths)

Present the plan as:

```
Proposed actions (require your approval):
1. <action> — <reason>
2. <action> — <reason>

Reply "go" to proceed, or tell me which steps to skip.
```

### Config file safety

When reading `~/.openclaw/openclaw.json` for diagnosis, never dump the full file — it may contain API keys or credentials. Extract only specific keys:

```bash
node -e "
  const c = JSON.parse(require('fs').readFileSync(
    require('os').homedir() + '/.openclaw/openclaw.json', 'utf8'
  ));
  console.log(JSON.stringify({ version: c.version, port: c.port, nodeEnv: c.nodeEnv }));
" 2>&1
```

### Install-type specific handling

**npm-global installs:**
- Update with: `npm install -g openclaw@latest` (present for approval)
- EACCES fix: npm prefix migration (auto-apply, see table above)

**git-clone installs:**
Before suggesting `git pull`, inspect for local modifications:

```bash
INSTALL_DIR=$(dirname "$(dirname "$(which openclaw)")")
git -C "$INSTALL_DIR" status --short 2>&1
git -C "$INSTALL_DIR" log --oneline -5 2>&1
```

If local changes exist, include stash step in the approval plan. If no local changes, auto-apply `git pull` is acceptable.

**Docker installs:**

Identify the container name and the image it is running:

```bash
CONTAINER_NAME=$(docker ps -a --filter name=openclaw --format '{{.Names}}' | head -1)
docker inspect "$CONTAINER_NAME" --format '{{.Config.Image}} — created {{.Created}}' 2>/dev/null
```

Check whether a docker-compose.yml controls the lifecycle (preferred — use compose commands if so):

```bash
test -f ~/.openclaw/docker-compose.yml && echo "compose-managed" || \
test -f ~/openclaw/docker-compose.yml && echo "compose-managed" || echo "standalone-container"
```

For compose-managed installs, the update and recreate flow is:
```bash
# Present for approval:
docker compose -f <compose-file> pull
docker compose -f <compose-file> up -d
```

For standalone containers, present the pull + recreate plan (requires approval). Before recreating, capture the existing `docker run` arguments from the container inspect so they can be replicated:

```bash
docker inspect "$CONTAINER_NAME" --format \
  'Image: {{.Config.Image}}
Ports: {{json .HostConfig.PortBindings}}
Volumes: {{json .HostConfig.Binds}}
Env (non-secret): {{range .Config.Env}}{{if not (contains . "KEY") }}{{.}} {{end}}{{end}}' 2>/dev/null
```

**macOS / Docker Desktop specific checks:**
- VirtioFS is the default file-sharing backend in recent Docker Desktop versions. If volume mounts show permission errors, check Docker Desktop → Settings → Resources → File Sharing includes the host path.
- Memory limits: Docker Desktop defaults to 50% of host RAM. If openclaw OOMs, advise increasing Docker Desktop memory via Settings → Resources.
- UID/GID mismatch: files written by the container may be owned by a different UID than the host user. Check: `stat -f '%u:%g' <host-mount-path>` and compare against `docker exec <container> id`.

Load `references/common-fixes.md` section 10 for detailed Docker-specific fix recipes.

---

## Phase 7 — Close Log Session

Append the session summary to `~/.openclaw/mechanic-log.md`:

```
### <ISO8601Z> — Session Complete
**Issues found:** <count>
**Auto-fixed:** <comma-separated list, or "none">
**Pending user action:** <comma-separated list, or "none">
**Final status:** RESOLVED | PARTIAL | ESCALATED
```

Status definitions:
- **RESOLVED** — all issues fixed
- **PARTIAL** — some issues fixed; user action pending for the rest
- **ESCALATED** — issues remain that could not be resolved; include next steps

If ESCALATED, provide:
- Link to openclaw GitHub issues: `https://github.com/openclaw/openclaw/issues`
- Link to troubleshooting docs: `https://docs.openclaw.ai/help/troubleshooting`
- The most relevant issue numbers surfaced in Phase 3

---

## Detailed Fix Reference

Load `references/common-fixes.md` when Phase 3 or Phase 4 surfaces a specific error message not covered by the auto-fix table above. The reference is indexed by error type: EACCES, EADDRINUSE, Node version, config corruption, npm cache, service won't start, PATH issues, git-clone state, Docker-specific issues (section 10), and version-specific known issues.
