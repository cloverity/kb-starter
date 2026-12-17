---
name: log
description: Show recent activity entries from the KB kb/log.md. Read-only.
argument-hint: "[N — number of entries, default 20]"
---

Display the latest entries from `kb/log.md` for the <Company> KB.

N = the number given in $ARGUMENTS, default 20.

## Steps

1. Read `kb/log.md`.
2. Show the latest N entries verbatim (top of file = newest).
3. Do not synthesize or summarize unless I explicitly ask.
4. If I want detail on a specific entry, I'll say so.

Input: $ARGUMENTS

Log head (newest first):
!`head -80 "${CLAUDE_PROJECT_DIR:-.}/kb/log.md" 2>/dev/null || echo "(no log)"`
