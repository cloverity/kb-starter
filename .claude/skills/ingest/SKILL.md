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
   body you legitimately rewrite — **and only on those**; a hash that was already
   mismatched belongs to the human, not to this run.
5. **Read `kb/rejections.md` for every page you are about to draft, before drafting it**
   (§4.1 step 5). An `open` row's reason and rejected body are inputs to this draft — a
   rejection nobody reads produces the same draft again. A page with an `escalated` row is
   not re-drafted until I clear it.
6. Apply edits using §3 page templates exactly, including the §3.0 frontmatter
   (`generated`, `body_hash`, `sources`, `classification`, `aliases`, `alias_denials`).
   `classification:` defaults to `internal`; in doubt ⇒ `confidential`, and flag it. The
   other fields: **omit rather than guess** — except `sources:`, which you **do** set on
   every page you write, incrementing it when this source is a new, distinct `raw/` file
   for a page that already had one. `/brief` reads it to weigh a page; nothing else writes
   it.
7. Cite every claim via `[[raw/...]]`.
8. **A named reference that doesn't earn a page goes to `kb/items.md` as a `weak-ref` row**
   — never dropped, never turned into a one-line stub. Two pages or two surface forms that
   may be the same entity produce a `merge-candidate` row, never a merge. **A mention that
   could resolve to two or more existing entities produces an `ambiguous` row** — this step
   is the only producer of that kind, so without it every ambiguous mention gets silently
   pinned to whichever page was read first. Never invent an entity and never guess what an
   abbreviation stands for.
9. **Check `alias_denials:` before writing any alias** — a human's removal must survive the
   next ingest. Same for a corrected `classification:`.
10. **Annotate uncertainty inline** with `<!-- kb-auto: single-source | unverified |
    contradicted | source-degraded — ... -->`. Categorical only, never a confidence number.
11. **Quoting `raw/` verbatim is default-deny.** No `classification:` on the target page ⇒
    stop and ask. Never fall back to permissive. What each level permits is the table in
    §3.0 — read it rather than guessing from the word.
12. **`raw/` is immutable** — never edit, rename or re-date a source in place.
13. Update `kb/index.md` for new entities, writing **only inside the
    `<!-- kb:generated:start ... -->` blocks**. The `index-flags` block is not yours —
    `/maintain` derives it (§4.5 repair 5).
14. **Close the gaps this source filled** (§4.1 step 8): scan `kb/gaps.md` for rows the
    pages you just wrote now answer, delete them, and name them in the log entry. A ledger
    that only grows stops being read.
15. Add to the **top** of `kb/log.md` (newest first):
    `## [YYYY-MM-DDTHH:MM+HH:MM] ingest | <summary>` (timestamp from `date -Iminutes`).
16. **If the source leaves something waiting on me, add a row to `kb/hitl.md`** — the ask
    and a link to the page; the detail stays on the page.
17. **If the source changes an entity's state, update the `Status:` line of its page** — and
    only there (AGENTS.md §2, "State lives in one place").
18. End with `git diff --stat` plus a summary listing, separately: pages written,
    `items.md` rows added, `gaps.md` rows closed, and anything `deferred: manual-edit`.
    Wait for my approval before committing.
19. **If I reject a draft, record it in `kb/rejections.md` before re-attempting** (§4.1
    step 12): date, page, my reason, the rejected body (path or excerpt — path only when
    the page is `confidential` or stricter, or has no `classification:` (default-deny), so
    its text never lands in the ledger, §6), `status: open`.
    Nothing else writes that file — an unrecorded rejection is one the next pass cannot
    learn from and the three-strike circuit breaker can never count. On my approval of a
    later draft, set that page's rows to `resolved`.

## Current state

Recent log (newest first):
!`head -40 "${CLAUDE_PROJECT_DIR:-.}/kb/log.md" 2>/dev/null || echo "(no log)"`

Files in raw/ (not in git):
!`find "${CLAUDE_PROJECT_DIR:-.}/kb/raw" -type f ! -name ".gitkeep" 2>/dev/null | head -20`

Candidate ledger (tail):
!`tail -15 "${CLAUDE_PROJECT_DIR:-.}/kb/items.md" 2>/dev/null || echo "(no items ledger)"`

Rejections (tail) — read before drafting any page listed here:
!`tail -15 "${CLAUDE_PROJECT_DIR:-.}/kb/rejections.md" 2>/dev/null || echo "(no rejections ledger)"`

Open gaps (tail) — close the rows this source fills:
!`tail -12 "${CLAUDE_PROJECT_DIR:-.}/kb/gaps.md" 2>/dev/null || echo "(no gaps ledger)"`

Git status:
!`git -C "${CLAUDE_PROJECT_DIR:-.}" status --short 2>/dev/null`
