---
name: digest
description: Aggregated digest of KB activity for a period (week / month / custom range). Useful for weekly reviews.
argument-hint: "[period: week (default) | month | 'YYYY-MM-DD..YYYY-MM-DD']"
---

Produce a digest of <Company> KB activity for the period given in $ARGUMENTS (default: week).

## Steps

1. Read `kb/log.md`.
2. Filter entries within the period (default = last 7 days).
3. Group by type — all seven: `ingest` / `decision` / `lint` / `maintain` / `refactor` /
   `note` / `bootstrap` (AGENTS.md §6, `log.md`). A type left out of this list falls out of every digest
   silently, which is how repair activity becomes invisible.
4. Produce readable markdown digest:
   - **What changed** (counts and highlights per category)
   - **New entities** added (people / clients / contracts / projects)
   - **Decisions** recorded (brief list with links)
   - **Lint findings** summary if any
   - **Repairs** applied by `/maintain`, if any
   - **Waiting on me** — open rows of `kb/hitl.md` (the ask + the link, no restated state)
5. **This is an export step — strip annotations here** (AGENTS.md §5). Any body or excerpt
   quoted from a page loses its `<!-- kb-auto: ... -->` markers before it goes into the
   digest; a digest is the likeliest way a body leaves the KB. Respect `classification:`
   too: `confidential` and `restricted` bodies are summarised, never quoted, and carry no
   figures (§3.0).
6. **Offer** to save to `kb/digests/YYYY-wNN.md` (weekly — ISO year + week number, e.g. `2026-w34.md`) or `kb/digests/YYYY-MM.md` (monthly) — don't save without my ok.
7. Do NOT rewrite log.md.

Input period: $ARGUMENTS

Today: !`date +%Y-%m-%d`

Log head (newest first):
!`head -120 "${CLAUDE_PROJECT_DIR:-.}/kb/log.md" 2>/dev/null || echo "(no log)"`
