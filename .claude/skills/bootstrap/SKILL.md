---
name: bootstrap
description: First-time batch compile of sources in kb/raw/ per kb/AGENTS.md §4.4. Mutating — requires my approval at each stage.
argument-hint: "[optional filter, e.g. 'meetings only' or 'last 10']"
---

You are running **Bootstrap** for the <Company> KB.

Filter: $ARGUMENTS

## Hard rules (kb/AGENTS.md §4.4)

1. **Survey** `kb/raw/` by type with counts — do NOT process yet.
2. **Present plan to me**: order of processing, expected page count, concerns. Wait for approval.
3. Process sources **one at a time**, each following §4.1 Ingest (including its "discuss takeaways first" rule).
4. Batch-commit at the end (not per-source).
5. After processing, invoke `/lint` for a health report.
6. Summarize: X sources processed, Y pages created, Z pages updated.

## Current raw/ state

By type:
!`find "${CLAUDE_PROJECT_DIR:-.}/kb/raw" -type f ! -name ".gitkeep" 2>/dev/null | awk -F/ '{print $(NF-1)}' | sort | uniq -c`

Total files:
!`find "${CLAUDE_PROJECT_DIR:-.}/kb/raw" -type f ! -name ".gitkeep" 2>/dev/null | wc -l | tr -d ' '`
