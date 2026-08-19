---
name: digest
description: Aggregated digest of KB activity for a period (week / month / custom range). Useful for weekly reviews.
argument-hint: "[period: week (default) | month | 'YYYY-MM-DD..YYYY-MM-DD']"
---

Produce a digest of <Company> KB activity for the period given in $ARGUMENTS (default: week).

## Steps

1. Read `kb/log.md`.
2. Filter entries within the period (default = last 7 days).
3. Group by type (`ingest` / `decision` / `lint` / `note` / `refactor`).
4. Produce readable markdown digest:
   - **What changed** (counts and highlights per category)
   - **New entities** added (people / clients / contracts / projects)
   - **Decisions** recorded (brief list with links)
   - **Lint findings** summary if any
5. **Offer** to save to `kb/digests/YYYY-Www.md` (weekly) or `kb/digests/YYYY-MM.md` (monthly) — don't save without my ok.
6. Do NOT rewrite log.md.

Input period: $ARGUMENTS

Today: !`date +%Y-%m-%d`

Log tail:
!`tail -80 "${CLAUDE_PROJECT_DIR:-.}/kb/log.md" 2>/dev/null || echo "(no log)"`
