# OpenClaw Common Fixes Reference

Load relevant sections when a matching error pattern is found in Phase 3 (online search) or Phase 4 (doctor/status output). Each section is indexed by symptom.

---

## 1. Permission / EACCES Errors

**Symptoms:** `EACCES: permission denied` during `npm install -g openclaw` or at startup; `Error: EACCES, permission denied '/usr/local/lib/node_modules'`

**Root causes:**
- npm global prefix is owned by root (common when npm was previously run with `sudo`)
- `~/.npm` cache directory has root-owned files

**Fix (auto-apply):**
```bash
# Migrate npm prefix to user-owned directory
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
```

Then advise user to add to shell rc (`~/.zshrc` or `~/.bashrc`):
```bash
export PATH=~/.npm-global/bin:$PATH
```

And reload: `source ~/.zshrc`

Then retry the install: `npm install -g openclaw` (present for approval)

**Fix ~/.npm ownership (present for approval):**
```bash
sudo chown -R $(whoami) ~/.npm
```

**Verification:**
```bash
npm config get prefix          # should show ~/.npm-global or a user-owned path
npm list -g openclaw           # should succeed without EACCES
openclaw doctor
```

---

## 2. Port Already in Use (EADDRINUSE)

**Symptoms:** `Error: listen EADDRINUSE: address already in use :::PORT`; openclaw starts then immediately exits; `openclaw status` shows stopped

**Root causes:**
- A prior openclaw process is still running
- Another service occupies the configured port

**Fix (auto-apply — restart):**
```bash
openclaw stop 2>/dev/null || true
sleep 1
openclaw start
openclaw status
```

If still failing, find the occupying process:
```bash
lsof -i :PORT 2>/dev/null        # replace PORT with the number from the error
```

**Fix — change port (present for approval, modifies config):**
```bash
node -e "
  const fs = require('fs'), os = require('os');
  const path = os.homedir() + '/.openclaw/openclaw.json';
  const c = JSON.parse(fs.readFileSync(path, 'utf8'));
  c.port = NEW_PORT;
  fs.writeFileSync(path, JSON.stringify(c, null, 2));
  console.log('port updated to', NEW_PORT);
"
```

**Verification:**
```bash
openclaw status
openclaw health
```

---

## 3. Node.js Version Incompatibility

**Symptoms:** `SyntaxError: Unexpected token '.'`, `ERR_INVALID_ARG_TYPE`, `TypeError: Cannot read properties of undefined`, startup crashes immediately on Node < 22.16

**Compatibility:**
- Node < 22.16 — **incompatible**
- Node 22.16–23.x — **supported**
- Node 24+ — **recommended**

**Fix via nvm (present for approval):**
```bash
nvm install 24
nvm use 24
nvm alias default 24
```

**Fix via fnm (present for approval):**
```bash
fnm install 24
fnm use 24
fnm default 24
```

**Fix via Homebrew on macOS (present for approval):**
```bash
brew install node@24
brew link node@24 --force --overwrite
```

After any Node version change, reinstall openclaw to rebuild native deps:
```bash
npm install -g openclaw
```
(Present reinstall for approval.)

**Verification:**
```bash
node --version           # should show v24.x.x
openclaw --version
openclaw doctor
```

---

## 4. Config File Corruption

**Symptoms:** `SyntaxError: Unexpected token in JSON at position N`; openclaw refuses to start; `openclaw doctor` reports "invalid JSON", "unknown key", or "type mismatch"

**Fix — run doctor repair first (auto-apply):**
```bash
openclaw doctor --repair
```

This creates a backup at `~/.openclaw/backups/<timestamp>.bak` before modifying the config.

**If doctor --repair itself fails — manual JSON lint:**
```bash
node -e "
  const fs = require('fs'), os = require('os');
  try {
    JSON.parse(fs.readFileSync(os.homedir() + '/.openclaw/openclaw.json', 'utf8'));
    console.log('JSON valid');
  } catch(e) {
    console.log('JSON error:', e.message);
  }
"
```

**Restore from backup (present for approval):**
```bash
ls -lt ~/.openclaw/backups/ | head -5      # find most recent backup
cp ~/.openclaw/backups/<timestamp>.bak ~/.openclaw/openclaw.json
```

**If no backup exists — reinitialize config (present for approval):**
```bash
mv ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.broken
openclaw setup        # recreates defaults without overwriting workspace
```

**Verification:**
```bash
openclaw doctor       # should report clean
openclaw start
openclaw status
```

---

## 5. Stale / Corrupt npm Cache

**Symptoms:** `npm install` hangs or fails with `EINTEGRITY`, `ETIMEDOUT`, `npm ERR! code EINTEGRITY`, checksum mismatch warnings

**Fix (auto-apply):**
```bash
npm cache clean --force
npm cache verify
```

Then retry the install (present for approval):
```bash
npm install -g openclaw@latest
```

**Verification:**
```bash
npm cache verify        # should show "verified"
openclaw --version
```

---

## 6. Service Won't Start (General)

**Symptoms:** `openclaw start` exits immediately with no visible error; `openclaw status` shows stopped or unknown

**Diagnostic chain:**

1. Check the log for the last error:
```bash
tail -n 100 ~/.openclaw/logs/openclaw.log 2>/dev/null
tail -n 100 ~/.openclaw/logs/error.log 2>/dev/null
```

2. Cross-reference the error output against other sections in this file:
   - Permission error → Section 1
   - Port in use → Section 2
   - Node syntax error → Section 3
   - JSON parse error → Section 4

3. If no log files exist:
```bash
ls ~/.openclaw/logs/ 2>/dev/null || echo "logs directory absent"
```

Absent logs often means the process is crashing before initializing the logger — check Node version (Section 3) and config validity (Section 4) first.

4. Run in foreground for direct output (auto-apply — safe diagnostic):
```bash
openclaw start --foreground 2>&1 | head -50
```
(Command name may vary by version; try `openclaw run` or `openclaw serve` as alternatives.)

**Verification:**
```bash
openclaw status
openclaw health
```

---

## 7. PATH / Binary Not Found After Install

**Symptoms:** `command not found: openclaw` despite `npm install -g openclaw` completing successfully

**Root causes:**
- npm global bin directory not in `$PATH`
- Shell not reloaded after PATH change

**Diagnostic:**
```bash
npm config get prefix                    # shows npm global prefix
ls "$(npm config get prefix)/bin/" | grep openclaw
```

**Fix (auto-apply — display advice only, not shell modification):**

Determine which shell rc file to update:
```bash
echo $SHELL
```

For zsh (`~/.zshrc`) or bash (`~/.bashrc` / `~/.bash_profile`), advise the user to add:
```bash
export PATH="$(npm config get prefix)/bin:$PATH"
```

Then: `source ~/.zshrc` (or appropriate rc file) or open a new terminal window.

**If npm prefix was migrated to `~/.npm-global` (Section 1):**
```bash
export PATH=~/.npm-global/bin:$PATH
```

**Verification:**
```bash
which openclaw
openclaw --version
```

---

## 8. git-clone Install: Diverged / Dirty State

**Symptoms:** openclaw behaves differently from documented behavior; version reports a commit hash instead of a semver; errors that match no known npm release

**Diagnostic:**
```bash
INSTALL_DIR=$(dirname "$(dirname "$(which openclaw)")")
git -C "$INSTALL_DIR" status --short 2>&1
git -C "$INSTALL_DIR" log --oneline -5 2>&1
git -C "$INSTALL_DIR" remote -v 2>&1
```

**If no local modifications — update (auto-apply):**
```bash
git -C "$INSTALL_DIR" pull
cd "$INSTALL_DIR" && npm install 2>&1    # rebuild deps after pull
```

**If local modifications exist (present for approval):**
```bash
git -C "$INSTALL_DIR" stash
git -C "$INSTALL_DIR" pull
git -C "$INSTALL_DIR" stash pop          # may require conflict resolution
cd "$INSTALL_DIR" && npm install
```

**Verification:**
```bash
openclaw --version
openclaw doctor
```

---

## 10. Docker / Docker Desktop for Mac Issues

### 10a. Docker Desktop Not Running

**Symptoms:** `docker info` fails with `Cannot connect to the Docker daemon`; all docker commands error

**Fix (manual — advise user):**
Open Docker Desktop from /Applications or the menu bar icon. Wait for the whale icon to stop animating before retrying. There is no CLI command to start Docker Desktop itself from a terminal on macOS.

**Verification:**
```bash
docker info 2>&1 | head -3
docker ps 2>/dev/null
```

---

### 10b. Container in Crash Loop / Exit Loop

**Symptoms:** `docker ps -a` shows container `Restarting (N) X seconds ago`; container exits immediately after `docker start`

**Diagnostic — read the last crash logs:**
```bash
CONTAINER_NAME=$(docker ps -a --filter name=openclaw --format '{{.Names}}' | head -1)
docker logs --tail 200 "$CONTAINER_NAME" 2>&1
```

Cross-reference crash output against other sections:
- Config JSON error → Section 4 (run doctor inside container)
- Port conflict → Section 2 (check host port mapping)
- Permission error → Section 10d
- OOM killed → Section 10e

**If cause is identified and fixed, restart (auto-apply):**
```bash
docker restart "$CONTAINER_NAME"
sleep 3
docker ps --filter name=openclaw
```

**If crash loop persists after restart (present for approval — destructive):**
```bash
# Remove and recreate the container (preserves volumes)
docker rm -f "$CONTAINER_NAME"
docker run ... # reconstruct from inspect output captured in Phase 6
```

---

### 10c. Image Update (Pull + Recreate)

**Symptoms:** user wants to update openclaw; known bug fixed in a newer image

**Check current image and available tags (safe, auto-apply):**
```bash
docker images --filter reference='*openclaw*' --format 'table {{.Repository}}\t{{.Tag}}\t{{.CreatedAt}}'
docker pull openclaw/openclaw:latest --dry-run 2>/dev/null || \
  docker manifest inspect openclaw/openclaw:latest 2>/dev/null | python3 -c "import sys,json; d=json.load(sys.stdin); print('remote digest:', d.get('config',{}).get('digest','unknown'))"
```

**Full update flow (present for approval):**

For compose-managed installs:
```bash
docker compose -f <compose-file> pull
docker compose -f <compose-file> up -d
```

For standalone containers:
```bash
# 1. Pull new image
docker pull openclaw/openclaw:latest

# 2. Stop and remove old container (data is in volumes, not container)
docker stop "$CONTAINER_NAME"
docker rm "$CONTAINER_NAME"

# 3. Recreate with same volume/port arguments (captured during Phase 6)
docker run -d --name "$CONTAINER_NAME" \
  -p <host_port>:<container_port> \
  -v <host_config>:/path/to/config \
  openclaw/openclaw:latest
```

**Verification:**
```bash
docker ps --filter name=openclaw
docker exec "$CONTAINER_NAME" openclaw --version
```

---

### 10d. Volume Mount Permission Errors (macOS / Docker Desktop)

**Symptoms:** openclaw logs show `EACCES`, `permission denied`, or `EROFS` on files inside the container; files in the host-side mount are owned by root or wrong UID

**Root causes:**
- Container process runs as a non-root UID (e.g., 1000) but host mount is owned by root or a different UID
- Docker Desktop VirtioFS path not added to File Sharing allowlist

**Diagnostic (safe — checks only existence/ownership, not contents):**
```bash
CONTAINER_NAME=$(docker ps -a --filter name=openclaw --format '{{.Names}}' | head -1)

# Get volume source paths (host side)
docker inspect "$CONTAINER_NAME" --format '{{json .Mounts}}' | \
  python3 -c "import sys,json; [print(m.get('Source','')) for m in json.load(sys.stdin) if m.get('Source')]"

# Check ownership of each source path (do NOT list contents — only stat the directory itself)
# Run stat on the directory, not ls inside it
```

For each host source path `$HOSTPATH`:
```bash
stat -f '%Su:%Sg %Sp %N' "$HOSTPATH" 2>/dev/null   # macOS stat
```

**Check container user:**
```bash
docker exec "$CONTAINER_NAME" id 2>/dev/null
```

**Fix — ownership mismatch (present for approval):**
```bash
sudo chown -R <uid>:<gid> "$HOSTPATH"
# uid:gid from 'docker exec ... id' output
```

**Fix — Docker Desktop file sharing:**
If the path is not under `/Users`, add it explicitly in Docker Desktop → Settings → Resources → File Sharing, then restart Docker Desktop.

**Verification:**
```bash
docker restart "$CONTAINER_NAME"
docker logs --tail 30 "$CONTAINER_NAME" 2>&1 | grep -i "permission\|EACCES\|error"
```

---

### 10e. Docker Desktop Memory / OOM

**Symptoms:** container killed with exit code 137; `docker logs` shows `Killed`; Docker Desktop shows high memory usage

**Check resource limits:**
```bash
docker info 2>/dev/null | grep -E "Total Memory|CPUs"
docker stats "$CONTAINER_NAME" --no-stream 2>/dev/null
```

**Fix (manual — advise user):**
Increase Docker Desktop memory allocation: Docker Desktop → Settings → Resources → Memory. Recommended minimum for openclaw: 4 GB. After changing, click "Apply & Restart."

There is no CLI command to change Docker Desktop resource limits.

**Verification:**
```bash
docker restart "$CONTAINER_NAME"
docker stats "$CONTAINER_NAME" --no-stream
```

---

### 10f. Port Mapping Conflicts (Docker)

**Symptoms:** `docker start` fails with `Bind for 0.0.0.0:PORT failed: port is already allocated`; openclaw container won't start

**Diagnostic:**
```bash
# Find what's using the port on the host
lsof -i :PORT 2>/dev/null
docker ps --format 'table {{.Names}}\t{{.Ports}}' | grep PORT
```

**Fix — stop conflicting container (auto-apply if it's another openclaw container):**
```bash
docker stop <conflicting_container>
docker start "$CONTAINER_NAME"
```

**Fix — remap port (present for approval — requires container recreation):**
```bash
docker stop "$CONTAINER_NAME"
docker rm "$CONTAINER_NAME"
docker run -d --name "$CONTAINER_NAME" -p <new_host_port>:<container_port> <other_args> openclaw/openclaw:latest
```

---

## 9. Version-Specific Known Issues Index

This section is populated at runtime during Phase 3 from WebSearch results. Use this template for each finding:

| Version | Issue | GitHub # | Status | Workaround |
|---|---|---|---|---|
| (populated during session) | | | | |

Persist notable recurring issues here after a session to speed up future diagnoses. Format:

```
### <version range>
- **Issue:** <short description>
- **GitHub:** #<number> — <title>
- **Status:** open | closed | fixed in <version>
- **Workaround:** <one-line fix or reference to section above>
```
