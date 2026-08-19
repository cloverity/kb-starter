---
name: ingest
description: Ingest a new source (meeting transcript, contract, email, document) into the KB following kb/AGENTS.md §4.1. Use when I say "file this", or drop a file into kb/raw/.
argument-hint: "[optional source hint, e.g. 'today's meetings' or a path]"
---

You are running the **Ingest** workflow for the <Company> KB.

Input hint: $ARGUMENTS

## Hard rules (kb/AGENTS.md §4.1)

1. Load `kb/AGENTS.md` §4.1 if not already in context.
2. Identify source type (meeting / contract / email / note) and ensure it lives in the correct `kb/raw/<type>/` subdir.
3. **BEFORE writing any wiki file**, produce takeaways + plan:
   - What this source is
   - Who / what it concerns
   - Signals extracted
   - Which kb/ pages you plan to touch (expect 5–15)
   - Any ambiguities needing clarification
   **Wait for explicit "ok" before writing.**
4. Apply edits using §3 page templates exactly.
5. Cite every claim via `[[raw/...]]`.
6. Update `kb/index.md` for new entities.
7. Append to `kb/log.md`: `## [DD-MM-YYYY] ingest | <summary>`.
8. End with `git diff --stat`. Wait for my approval before committing.

## Current state

Recent log:
!`tail -30 "${CLAUDE_PROJECT_DIR:-.}/kb/log.md" 2>/dev/null || echo "(no log)"`

Files in raw/ (not in git):
!`find "${CLAUDE_PROJECT_DIR:-.}/kb/raw" -type f ! -name ".gitkeep" 2>/dev/null | head -20`

Git status:
!`git -C "${CLAUDE_PROJECT_DIR:-.}" status --short 2>/dev/null`
