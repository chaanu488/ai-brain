---
name: git-deploy-workflow
description: >
  Automates the full routine web deployment workflow in git repos: syncing all branches,
  fetching untracked remote branches, merging feature branches into staging or main,
  detecting changed files, and generating SCP upload commands. Use this skill whenever
  the user says "deploy", "merge feature into staging/main", "sync branches", "generate
  scp list", "pull all branches", or describes a multi-step git deploy routine. Also
  trigger when they say things like "let's deploy", "push to staging", or "what files
  changed after merge". This skill handles conflict pausing and resume — do not skip it
  for interactive git workflows.
disable-model-invocation: true
---

# Git Deploy Workflow

**SYNC → BRANCH SELECT → MERGE → SCP LIST**

## Context Budget Rules

Each step uses **one Bash call** that returns only a summary line per branch — never raw git
output. This keeps token usage flat regardless of repo size.

- ✅ Run loop inside the script, return summary
- ❌ Never call git once per branch in separate tool calls
- ❌ Never return raw `git pull` / `git log` output to context

---

## Pre-flight: Parse the Prompt

Extract from user's message before running anything:

| Field | Example patterns |
|---|---|
| `TARGET` | `to staging`, `merge to main`, `→ main` |
| `BRANCHES` | `feature/login`, `update-preview, fix-noti` |
| `REMOTE_USER` | `nc-user@...` |
| `REMOTE_HOST` | `@172.0.11.10` |
| `REMOTE_PATH` | `:/home/nc-user/frontend` or trailing path token |

SCP parse priority (most → least specific):
1. `user@host:/path` → all three extracted
2. `user@host /path` → all three (space-separated)
3. `user@host` only → user+host extracted; ask only for path later
4. Nothing → ask for full target at Step 5

---

## Step 1 — SYNC (1 Bash call)

Run this entire block as **one script**. It fetches, pulls all tracked branches, and detects
new remote branches. Returns only a terse summary — no raw git output.

```bash
#!/usr/bin/env bash
set -euo pipefail

git fetch --all --prune 2>&1 | grep -E 'error:|fatal:' || true

UPDATED=() CURRENT=() GONE=() NEW_REMOTE=()
CURRENT_BRANCH=$(git rev-parse --abbrev-ref HEAD)

while IFS= read -r line; do
  branch=$(echo "$line" | awk '{print $1}' | sed 's/\*//')
  upstream=$(git rev-parse --abbrev-ref "${branch}@{upstream}" 2>/dev/null || echo "")

  if [ -z "$upstream" ]; then
    GONE+=("$branch")
    continue
  fi

  git checkout -q "$branch" 2>/dev/null
  result=$(git pull --ff-only 2>&1)

  if echo "$result" | grep -q "Already up to date"; then
    CURRENT+=("$branch")
  elif echo "$result" | grep -q "Fast-forward\|fast-forward"; then
    UPDATED+=("$branch")
  else
    # non-ff pull — report as warning, don't auto-merge
    GONE+=("⚠ $branch: needs manual pull (non-fast-forward)")
  fi
done < <(git branch)

git checkout -q "$CURRENT_BRANCH" 2>/dev/null

# Detect untracked remote branches
comm -23 \
  <(git branch -r | grep -v '\->' | sed 's|  origin/||' | sort) \
  <(git branch | sed 's/\* //' | sed 's/ //' | sort) \
  > /tmp/_new_remotes.txt

[ ${#UPDATED[@]}  -gt 0 ] && echo "↑ updated : ${UPDATED[*]}"
[ ${#CURRENT[@]}  -gt 0 ] && echo "✓ current : ${CURRENT[*]}"
[ ${#GONE[@]}     -gt 0 ] && echo "⚠ skipped : ${GONE[*]}"
[ -s /tmp/_new_remotes.txt ] && echo "NEW_REMOTE:$(cat /tmp/_new_remotes.txt | tr '\n' ',')"
echo "SYNC_DONE"
```

**After running:** If `NEW_REMOTE:` line appears, ask the user per branch:
> `🔍 New remote: origin/<n>. Track locally? [y/n]`

If yes — check clash first, then `git checkout -b <n> origin/<n>`.
Name clash with wrong tracking → warn, ask user to resolve manually.

---

## Step 2 — BRANCH SELECT (1 Bash call)

⚠️ **SAFETY GATE — never skip. Never merge without explicit user confirmation.**
Merging unapproved branches into main/staging can break production.

Run one script to collect available branches with their sync status:

```bash
#!/usr/bin/env bash
TARGET="${1:-staging}"   # pass target as arg

# Feature branches = everything except protected names
git branch | sed 's/\* //' | sed 's/ //' \
  | grep -vE "^(main|master|staging|${TARGET})$" \
  | while read -r b; do
      # was this branch in the UPDATED list from Step 1?
      behind=$(git rev-list --count "origin/${b}..${b}" 2>/dev/null || echo "?")
      ahead=$(git rev-list  --count "${b}..origin/${b}" 2>/dev/null || echo "?")
      echo "${b}|ahead:${ahead}|behind:${behind}"
    done
```

Format the output as a numbered list for the user:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 Available branches  →  target: <target>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. feature/login        (↑ updated)
  2. update-preview       (↑ updated)
  3. fix-noti             (✓ current)
  4. hotfix/typo          (✓ current)

Which to merge? (e.g. "1,3" or names)
⚠ Only include branches that have been reviewed and approved.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### If branches were already named in the prompt

Skip the list — show the plan instead and wait for `ok`:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔀 MERGE PLAN — confirm before proceeding
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Target : <target>
  1. <branch-1>
  2. <branch-2>
  3. <branch-3>

Type 'ok' to proceed, or edit the list.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Do not continue to Step 3 until user confirms.**

---

## Step 3 — MERGE (1 Bash call per branch)

**Before the first merge, record the global SHA once:**

```bash
git checkout <target>
GLOBAL_PRE_MERGE_SHA=$(git rev-parse HEAD)
echo $GLOBAL_PRE_MERGE_SHA   # keep this value for Step 5
```

Then for each confirmed branch, run **one script** that merges and returns a single status line:

```bash
#!/usr/bin/env bash
BRANCH="$1"
TARGET="$2"

git checkout -q "$TARGET"

# Check if FF is possible
if git merge-base --is-ancestor "$TARGET" "$BRANCH" 2>/dev/null; then
  FF="yes"
else
  FF="no"
fi

result=$(git merge "$BRANCH" 2>&1)
exit_code=$?

if [ $exit_code -ne 0 ]; then
  # Collect ALL conflicted files in one go
  conflicts=$(git diff --name-only --diff-filter=U | tr '\n' '|')
  echo "CONFLICT|${BRANCH}|${TARGET}|${FF}|${conflicts}"
  exit 1
fi

if echo "$result" | grep -q "Already up to date"; then
  echo "SKIP|${BRANCH}: already in ${TARGET}"
elif [ "$FF" = "yes" ]; then
  echo "OK_FF|${BRANCH} → ${TARGET} (fast-forward)"
else
  echo "OK_MC|${BRANCH} → ${TARGET} (merge commit)"
fi
```

Parse the output line:
- `OK_FF` / `OK_MC` → log result, continue to next branch
- `SKIP` → log, continue
- `CONFLICT` → STOP, go to Step 4 with the conflicted files already in hand

After conflict resolution and resume → auto-run this script for the next branch:
> `▶ Continuing: <next-branch>`

User can type `abort` to skip remaining branches and jump to Step 5 with what has merged so far.

---

## Step 4 — CONFLICTS: Pause, Review, Resume

Triggered when Step 3 returns `CONFLICT`. The conflicted file list already came from that
script — **no extra git call needed** for the file list.

For each conflicted file, run **one inspection script**:

```bash
#!/usr/bin/env bash
FILE="$1"
BRANCH="$2"

# Get a compact diff: only changed hunk headers + lines, max 40 lines
echo "=== OURS ==="
git show HEAD:"$FILE" 2>/dev/null | head -20
echo "=== THEIRS ==="
git show "$BRANCH":"$FILE" 2>/dev/null | head -20
echo "=== DIFF ==="
git diff HEAD..."$BRANCH" -- "$FILE" | head -30
```

Show the full conflict block at once — never pause per file:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⛔ MERGE CONFLICT — Paused
Merging: <branch> → <target>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Conflicted files: <N>

📄 <filepath>
   Ours   (<target>): <one-line summary>
   Theirs (<branch>): <one-line summary>
   💡 Recommendation: keep <ours|theirs> — <reason>

[repeat for every file before pausing]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Resolve in your editor, then type: resume
(or 'abort' to cancel remaining merges)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Recommendation logic (apply in order):**
1. Theirs adds lines ours doesn't touch → keep theirs
2. Feature branch is the intentional source of the change → keep theirs
3. Target was modified more recently in log → keep ours
4. Unclear → `💡 Unclear — inspect both sides`

**On resume (1 Bash call):**

```bash
# Check if any conflicts remain
remaining=$(git diff --name-only --diff-filter=U)
if [ -n "$remaining" ]; then
  echo "STILL_CONFLICTED|$remaining"
else
  git add .
  git commit -m "Merge ${BRANCH} into ${TARGET}"
  echo "RESOLVED"
fi
```

- `STILL_CONFLICTED` → show file list, pause again
- `RESOLVED` → continue next branch in list

---

## Step 5 — SCP LIST (1 Bash call)

### Resolve SCP target first (no Bash needed — pure logic)

Priority:
1. Parsed from prompt → use directly, ask nothing
2. `.deploy-config` exists → load it
3. Neither → ask once

If prompt host ≠ config host:
> `⚠ Prompt: 172.1.11.10  vs  .deploy-config: 172.0.11.10 — use which? [prompt/config]`

If only path is missing (user gave `user@host` but no path):
- Check config for `REMOTE_BASE` matching that host → use it
- Otherwise ask: `Remote path on <host>?`
- Do NOT re-ask user/host already provided

Offer to save after resolving:
> `Save <user>@<host>:<path> to .deploy-config? [y/n]`

### Generate SCP list (1 Bash call)

```bash
#!/usr/bin/env bash
PRE_SHA="$1"
REMOTE_USER="$2"
REMOTE_HOST="$3"
REMOTE_BASE="$4"   # e.g. /home/nc-user/frontend

# All files changed across every branch merged this session
git diff --name-only "$PRE_SHA" HEAD \
  | grep -vE '^\.git|^\.deploy-config|^node_modules|\.md$|\.gitignore|package-lock\.json' \
  | while read -r f; do
      echo "scp ${f} ${REMOTE_USER}@${REMOTE_HOST}:${REMOTE_BASE}/${f}"
    done
```

Output:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📦 SCP UPLOAD LIST — <N> files
    merged: <b1>, <b2>, <b3> → <target>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
scp src/login.php nc-user@172.0.11.10:/home/nc-user/frontend/src/login.php
scp assets/style.css nc-user@172.0.11.10:/home/nc-user/frontend/assets/style.css
...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠ NOT run automatically — copy and run manually.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

If 0 files → `✓ No file changes — SCP list is empty`

---

## Tool Call Budget per Workflow Run

| Step | Bash calls | Notes |
|---|---|---|
| SYNC | 1 | loop inside script |
| Track new remote (per branch asked) | 1 | only if new remotes found |
| BRANCH SELECT | 1 | list + status in one call |
| MERGE (per branch) | 1 each | exits immediately on conflict |
| CONFLICT inspect (per file) | 1 each | only when conflict occurs |
| CONFLICT resume check | 1 | |
| SCP list | 1 | |
| **Happy path total (3 branches)** | **~6** | |
| **With 1 conflict (2 files)** | **~9** | |

---

## Full Output Structure

```
━━ SYNC ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
↑ updated : main staging feature/login
✓ current : fix-noti
⚠ skipped : hotfix/old (upstream gone)

━━ BRANCH SELECT ━━━━━━━━━━━━━━━━━━━━━
[list or plan + WAIT for user confirm]

━━ MERGE ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✓ feature/login → staging (fast-forward)
✓ fix-noti → staging (merge commit)

━━ CONFLICTS ━━━━━━━━━━━━━━━━━━━━━━━━━  ← only if needed
[full conflict block + PAUSE]

━━ SCP LIST ━━━━━━━━━━━━━━━━━━━━━━━━━━
[copy-pasteable scp commands]
```

---

## Edge Cases

| Situation | Action |
|---|---|
| Branch has no upstream | Skip in SYNC script, report in `⚠ skipped` line |
| Non-FF pull needed | Report in `⚠ skipped`, user handles manually |
| Merge already up to date | `SKIP` from merge script, log and continue |
| Multiple conflicts | All files listed before pausing — never one at a time |
| Remote name clashes with local | Warn, ask user to resolve manually |
| Resume with conflicts still present | `STILL_CONFLICTED` → re-show and pause |
| User types `abort` | Cancel remaining branches, proceed to SCP |
| `GLOBAL_PRE_MERGE_SHA` missing (user jumps to SCP) | Ask for SHA or ref to diff against |
| Prompt host ≠ config host | Ask which — never override silently |
| `user@host` without path | Ask only for path |
