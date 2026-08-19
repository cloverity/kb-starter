---
name: lint
description: Run health checks on the KB per kb/AGENTS.md §4.3. Report-only; does NOT auto-fix. Safe to run unattended / on a schedule.
---

You are running the **Lint** workflow for the <Company> KB.

## Checks (kb/AGENTS.md §4.3)

Run all 9 checks and produce a structured report:

1. **Contradictions** between pages about the same entity
2. **Stale people** (no mention in log.md 60+ days, status still `active`)
3. **Expired contracts** (renewal date passed, status not updated)
4. **Upcoming renewals** (within 30 days, not flagged in index.md)
5. **Orphan pages** (no backlinks from anywhere)
6. **Broken `[[links]]`** (pointing to non-existent pages)
7. **Missing cross-references** (entity mentioned by name but not linked)
8. **Unsourced claims** (content with no `Sources:` section citing `[[raw/...]]`)
9. **Data gaps** (e.g., `client.md` references contract page that doesn't exist)

## Output

Write the full report to `kb/reports/YYYY-MM-DD_lint.md`. Include counts per check and specific findings with file paths.

Append to `kb/log.md`:
```
## [DD-MM-YYYY] lint | <short count summary>
Report: [[reports/YYYY-MM-DD_lint.md]]
```

**Do NOT apply any fixes.** Report only.

## Scope

Pages in scope:
!`find "${CLAUDE_PROJECT_DIR:-.}/kb" -name "*.md" -not -path "*/raw/*" -not -path "*/reports/*" 2>/dev/null | wc -l | tr -d ' '` wiki pages.

Today:
!`date +%Y-%m-%d`
