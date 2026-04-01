# Conflict Analysis Guide

When a merge conflict occurs, this guide helps you form a recommendation for each file.

---

## Reading conflict markers

A conflict block looks like:
```
... current content on target ...
... incoming content from feature branch ...
```

- **OURS** = target branch (staging or main) — what's currently deployed or stable
- **THEIRS** = feature branch — what the developer is trying to add

---

## Decision heuristics (in priority order)

### 1. Environment-sensitive values → always keep OURS
Files: `config/`, `*.env`, `*.yaml`, `*.json` config files, database connection strings.  
Reasoning: Dev/local values from a feature branch must never reach staging or main.  
Signal words: `localhost`, `dev-`, `127.0.0.1`, `test_`, `debug: true`.

### 2. Additive changes from THEIRS (new function, new endpoint) → prefer THEIRS + port OURS
If THEIRS adds a new capability and OURS has only a small tweak to existing code:
- Keep THEIRS as the base
- Manually re-apply the small change from OURS afterward
- Recommendation text: "Keep THEIRS, then re-apply [describe OURS change] manually."

### 3. Both sides modify same logic → flag for human judgment
If both sides change the same function/block in conflicting ways with no clear winner:
- Do NOT guess
- Recommendation text: "Both sides change the same logic. Review required — cannot auto-recommend."
- Still show what each side does in plain language

### 4. OURS has a bug fix that THEIRS overwrites → keep OURS
Check git log for the commit message. If OURS was a bugfix commit and THEIRS reverts it:
- Recommendation: "Keep OURS — contains a bug fix. THEIRS appears to be based on older code."

### 5. THEIRS is newer and OURS is a no-op (whitespace, comments) → keep THEIRS
If OURS only has formatting or comment changes but THEIRS has real logic:
- Recommendation: "Keep THEIRS — OURS only has formatting/comment changes."

---

## Recommendation format

Always output:
```
⭐ Recommendation: Keep [OURS|THEIRS] — [one sentence reason].
   Suggested action: [what to do, e.g., "Accept theirs, then manually re-apply the config tweak from ours."]
```

If genuinely ambiguous:
```
⭐ Recommendation: Manual review required — [reason why it's ambiguous].
   Suggested action: Open the file and decide which version of [describe the logic] should win.
```

---

## Plain-language summarization of diffs

When summarizing what each side changed, use:
- **Function-level**: "Added `refreshToken()` function"
- **Config-level**: "Changed DB_HOST from prod-db-01 to dev-db-local"
- **Structure-level**: "Moved auth middleware to a separate file"
- **Removal**: "Removed legacy `login_v1()` function"

Avoid: raw diff syntax, line numbers, variable names unless essential for clarity.
