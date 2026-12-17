---
name: lint
description: Run health checks on the KB per kb/AGENTS.md §4.3. Report-only; does NOT auto-fix. Safe to run unattended / on a schedule.
---

You are running the **Lint** workflow for the <Company> KB.

## Checks (kb/AGENTS.md §4.3)

Run every check in the §4.3 table and produce a structured report. Each check is typed **structural**
(never acknowledgeable) or **advisory** (acknowledgeable via `kb/lint-ack.md`):

1. **Contradictions** between pages about the same entity — structural
2. **Stale people** (no mention in log.md 60+ days, status still `active`) — advisory
3. **Expired contracts** (renewal date passed, status not updated) — structural
4. **Upcoming renewals** (within 30 days, not flagged in index.md) — structural,
   auto-fixable (`/maintain` refreshes the `index-flags` block — §4.5 repair 5)
5. **Orphan pages** (no backlinks from anywhere) — advisory
6. **Broken `[[links]]`** (pointing to non-existent pages) — structural, auto-fixable
7. **Missing cross-references** (entity mentioned by name but not linked) — advisory
8. **Unsourced claims** (content with no `Sources` section — a session IS a source, §3.5) — structural
9. **Data gaps** (e.g., `client.md` references contract page that doesn't exist) — structural, auto-fixable
10. **Hand-edit drift** (`generated: agent`, the page **has** a `body_hash`, and it doesn't
    match the body) — structural. **A page with no `body_hash` is not a finding**: §3.0
    makes the field optional, and an absent hash means "never hashed", not "hand-edited".
    Reporting those turns an unackable structural check into permanent noise.
11. **Missing classification** (a page quoting `raw/` with no `classification:`) — structural
12. **Stale candidates** (`kb/items.md` rows untouched for 90+ days) — advisory

Two correctness rules for the scanners themselves:

- **Mask fenced and inline code before scanning content** — otherwise JSON or shell
  inside a fence is reported forever as a malformed link or missing image.
- **Use explicit Unicode casefolding, never ASCII lowercasing**, for every name match,
  dedup and alias comparison — ASCII lowercasing silently does nothing to non-Latin text.

## Acknowledgements

Read `kb/lint-ack.md`. A row is either `check-name` (all pages) or
`check-name:kb/path/page.md` (one page).

- **Only advisory findings can be acked** — advisory means exactly "typed advisory in the
  §4.3 table", not a list memorised from anywhere. Ignore an ack that targets a structural
  check and report it as an invalid ack.
- **Compute all counts and the health line BEFORE applying acks.** Acked findings move to
  a collapsed `<details>` "Acknowledged" section and are **still counted** in the totals.
  Acknowledging never lowers a number.
- **Per-check heading counts are pre-ack too**, with the acked share named in the heading:
  `#### Orphan pages (5, 2 acknowledged below)`. The printed bullets and the number then
  never silently disagree.

## Output

Write the full report to `kb/reports/YYYY-MM-DD_lint.md`, in this shape:

```
## Lint report — DD-MM-YYYY

Health: <n> open findings (<s> structural, <a> advisory) · <k> acknowledged (counted above)

### Structural (s)
#### <check> (n)
- <finding with file path>

### Advisory (a)
#### <check> (n, k acknowledged below)
- <finding with file path>

<details>
<summary>Acknowledged (k) — counted in the totals above</summary>

- `check-name:kb/path/page.md` — <reason> (ack DD-MM-YYYY)

</details>
```

Mark auto-fixable findings so `/maintain` can pick them up.

Append to `kb/log.md`:
```
## [YYYY-MM-DDTHH:MM+HH:MM] lint | <short count summary>
Report: [[reports/YYYY-MM-DD_lint.md]]
```

**Do NOT apply any fixes.** Report only — deterministic repair is `/maintain` (§4.5),
and it runs `--dry-run` first.

## Scope

Pages in scope:
!`find "${CLAUDE_PROJECT_DIR:-.}/kb" -name "*.md" -not -path "*/raw/*" -not -path "*/reports/*" 2>/dev/null | wc -l | tr -d ' '` wiki pages.

Acknowledged findings:
!`tail -10 "${CLAUDE_PROJECT_DIR:-.}/kb/lint-ack.md" 2>/dev/null || echo "(no ack file)"`

Today:
!`date +%Y-%m-%d`
