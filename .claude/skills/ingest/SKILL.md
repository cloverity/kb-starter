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
4. **Before rewriting any existing page, check hand-edit protection** (§4.1 step 4):
   recompute the body sha256 and compare with `body_hash`. Mismatch ⇒ do NOT overwrite;
   report `deferred: manual-edit — <path>` and offer the change as a diff. An absent or
   empty `body_hash` means "never hashed", NOT "hand-edited". Re-sync the hash on every
   body you legitimately rewrite.
5. Apply edits using §3 page templates exactly, including the §3.0 frontmatter
   (`generated`, `body_hash`, `sources`, `classification`, `aliases`, `alias_denials`).
6. Cite every claim via `[[raw/...]]`.
7. **A named reference that doesn't earn a page goes to `kb/items.md` as a `weak-ref` row**
   — never dropped, never turned into a one-line stub. Two pages sharing an alias produce a
   `merge-candidate` row, never a merge.
8. **Check `alias_denials:` before writing any alias** — a human's removal must survive the
   next ingest.
9. **Annotate uncertainty inline** with `<!-- kb-auto: single-source | unverified |
   contradicted | source-degraded — ... -->`. Categorical only, never a confidence number.
10. **Quoting `raw/` verbatim is default-deny.** No `classification:` on the target page ⇒
    stop and ask. Never fall back to permissive.
11. **`raw/` is immutable** — never edit, rename or re-date a source in place.
12. Update `kb/index.md` for new entities, writing **only inside the
    `<!-- kb:generated:start ... -->` blocks**.
13. Append to `kb/log.md`: `## [DD-MM-YYYY] ingest | <summary>`.
14. End with `git diff --stat` plus a summary listing, separately: pages written,
    `items.md` rows added, and anything `deferred: manual-edit`. Wait for my approval
    before committing.

## Current state

Recent log:
!`tail -30 "${CLAUDE_PROJECT_DIR:-.}/kb/log.md" 2>/dev/null || echo "(no log)"`

Files in raw/ (not in git):
!`find "${CLAUDE_PROJECT_DIR:-.}/kb/raw" -type f ! -name ".gitkeep" 2>/dev/null | head -20`

Candidate ledger (tail):
!`tail -15 "${CLAUDE_PROJECT_DIR:-.}/kb/items.md" 2>/dev/null || echo "(no items ledger)"`

Git status:
!`git -C "${CLAUDE_PROJECT_DIR:-.}" status --short 2>/dev/null`
