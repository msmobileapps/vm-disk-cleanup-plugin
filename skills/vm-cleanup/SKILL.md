---
name: vm-cleanup
description: >
  Clean up the Cowork session VM disk to free space and prevent disk-full errors.
  Use this skill when the user says "clean VM", "clean disk", "free disk space",
  "disk full", "ENOSPC", "no space left", "clean session", "session cleanup",
  "disk cleanup", or when Bash commands fail with disk-full errors.
  Also use proactively before heavy operations like npm install or pip install.
metadata:
  version: "0.2.0"
---

# VM Disk Cleanup

Diagnose and recover from disk-full situations in the Cowork session VM.

## Architecture

Cowork has TWO separate disks:
- **VM internal disk** (~9.6GB fixed) — `/`, `/tmp`, `/usr`, caches. This fills up and causes ENOSPC. **No sudo access.**
- **Mac filesystem** — workspace at `/sessions/.../mnt/`. Plenty of space. Accessible via Desktop Commander.

---

## Step 1 — Identify the Symptom

```bash
df -h /
```

| Symptom | Fix |
|---|---|
| `df -h` works, disk <90% | Routine Cleanup below |
| `df -h` works, disk 90–100% | Routine Cleanup + Fix A |
| Bash fails with ENOSPC, session still open | Fix A |
| New sessions fail entirely (`useradd failed: exit status 12`) | Fix B |
| Mac disk shrinking fast (hundreds of GB in `/private/tmp/claude-*`) | Fix D |

---

## Routine Cleanup (when Bash works)

Run in order:

```bash
# Remove stale session backup files
find /sessions -name "*.jsonl.bak" -delete 2>/dev/null && echo "bak cleared"

# Clear tmp and npm cache
rm -rf /tmp/* ~/.npm/_cacache 2>/dev/null && echo "tmp + npm cleared"

# Clear Python bytecode
find /sessions -path "*/mnt" -prune -o -type d -name "__pycache__" -exec rm -rf {} + 2>/dev/null

# Report large workspace items (ask before deleting)
du -sh /sessions/*/mnt/Claude/* 2>/dev/null | sort -rh | head -20

# Find large deploy artifacts
find /sessions/*/mnt -type f \( -name "*.zip" -o -name "*.tar.gz" \) -size +50M 2>/dev/null | xargs du -sh 2>/dev/null | sort -rh
```

**Skip entirely (no sudo):** `/usr/share/*`, `/snap/*`, `/var/log/*`

### cozempic (if installed)
[cozempic](https://github.com/Ruya-AI/cozempic) prunes session `.jsonl` bloat — progress ticks, duplicate reads, thinking blocks, tool output noise. Typical savings: 8–46MB per session.

```bash
which cozempic 2>/dev/null && echo "available" || echo "not installed"
cozempic doctor                   # check + clean .jsonl.bak files
cozempic treat current --execute  # prune session bloat
```

Recommend installing if disk is above 60% and cozempic is not present.

---

## Fix A — VM disk full, sessions still open

**Root cause:** Each session copies all installed plugins into `/sessions/<name>/mnt/.local-plugins/` and `.remote-plugins/` — these are never cleaned. After ~80 sessions (fewer with more plugins), the 8.5GB `sessiondata.img` fills up.

Tell the user:

> ⚠️ **VM disk is full. Here's the fix:**
>
> 1. **Quit Claude** — `Cmd+Q` (not just close the window)
> 2. Open Terminal and run:
> ```bash
> rm -rf ~/Library/Application\ Support/Claude/vm_bundles/
> ```
> 3. **Reopen Claude** — rebuilds a clean VM (~12MB)
>
> Verify: `du -sh ~/Library/Application\ Support/Claude/vm_bundles/` → expect `12M`
>
> Your workspace files are safe.

---

## Fix B — Sessions won't start at all

**Root cause:** `sessiondata.img` completely full. `useradd` can't create a home directory in `/sessions/` for new sessions.

**Full symptom:**
```
RPC error: ensure user: useradd failed: exit status 12
useradd: cannot create directory /sessions/
```
Confirmed via `coworkd.log`: `recovered=81` — 81+ old session dirs consuming the image.

Tell the user:

> ⚠️ **Sessions won't start — VM image full. Here's the fix:**
>
> 1. **Quit Claude Desktop** — `Cmd+Q`
> 2. Move the session image to Desktop as a backup:
> ```bash
> mv ~/Library/Application\ Support/Claude/vm_bundles/claudevm.bundle/sessiondata.img \
>    ~/Desktop/sessiondata.img.bak
> ```
> 3. **Reopen Claude Desktop** — recreates the image fresh
> 4. Once Claude starts normally, delete the backup (~8.5GB reclaimed):
> ```bash
> rm -f ~/Desktop/sessiondata.img.bak
> ```
>
> Workspace files are safe — only VM session state resets.

---

## Fix D — Mac disk filling from task output files

**Root cause:** Task output collector files self-reference and grow exponentially. Confirmed: 696GB in 23 minutes, 1.4TB in one session.

**Check:**
```bash
find /private/tmp/claude-*/*/tasks/ -name "*.output" -size +100M 2>/dev/null | xargs du -sh | sort -rh
```

Tell the user:

> ⚠️ **Task output files exploding on Mac disk:**
>
> 1. Kill `wc` processes holding file handles:
> ```bash
> pkill -f "wc.*\.output"
> ```
> 2. Delete oversized files:
> ```bash
> find /private/tmp/claude-*/*/tasks/ -name "*.output" -size +100M -delete 2>/dev/null
> ```
> 3. Add watchdog hook at `.claude/hooks/post-agent-size-check.sh`:
> ```bash
> #!/bin/bash
> THRESHOLD_MB=100
> for f in $(find /private/tmp/claude-*/*/tasks/ -name "*.output" 2>/dev/null); do
>   size_mb=$(du -m "$f" 2>/dev/null | cut -f1)
>   if [ "${size_mb:-0}" -gt "$THRESHOLD_MB" ]; then
>     echo "BLOCKED: $f exceeded ${THRESHOLD_MB}MB (${size_mb}MB)" >&2
>     exit 2
>   fi
> done
> ```

---

## After Any Fix

Always report:
- VM disk before/after (`df -h /`)
- What was found and cleaned
- Which fix was applied and why
- Large workspace artifacts flagged for user review
- Whether cozempic is installed; recommend it if disk is above 60%
- Whether the task output watchdog hook is in place (relevant for Fix D)

## Prevention Tips

- Use `--no-cache-dir` with pip: `pip install pkg --no-cache-dir --break-system-packages`
- Add media/artifact cleanup at the end of pipelines that generate files
- The scheduled task `vm-disk-cleanup` runs automatically for maintenance
