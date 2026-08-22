---
name: maintain
description: Apply deterministic, auditable repairs to the KB per kb/AGENTS.md §4.5 — broken links via aliases, link-form normalisation, stubs for missing targets, body_hash re-sync. Dry-run first. Never merges pages or rewrites prose.
argument-hint: "[optional scope, e.g. a lint report path or 'broken links only']"
---

You are running the **Maintain** workflow for the <Company> KB.

Scope: $ARGUMENTS

Lint reports; maintain repairs. They are separate because a report nobody acts on rots,
and a repairer that uses judgement quietly destroys information.

## Allowed repairs (kb/AGENTS.md §4.5) — nothing else

1. Repair a broken `[[link]]` **only when the target resolves through an `aliases:` entry**.
   No fuzzy matching, no nearest-neighbour guessing.
2. Normalise link form to `[[canonical/path|Surface form]]`.
3. Create a stub for a link target that a data-gap finding says should exist: §3.0
   frontmatter, `sources: 0`, the backlink, nothing invented.
4. Re-sync `body_hash` after a legitimate body rewrite — forgetting this marks the page
   hand-edited forever.
5. Drop `kb/lint-ack.md` rows whose target page no longer exists.

## Forbidden — every one of these needs a human

- merging two pages (aliases are weak evidence, never merge authority)
- rewriting, reordering or "improving" prose
- resolving a contradiction between two pages
- promoting, closing or rewriting rows in `kb/items.md`
- deciding or changing a `classification:`
- touching anything under `kb/raw/`

If a repair needs a decision, it is not a maintain repair. Leave it for `/lint` to report.

## Procedure

1. Read the latest lint report in `kb/reports/` (or run the §4.3 checks) and take only the
   findings marked auto-fixable.
2. **Dry run first:** list every intended change as a diff. Change nothing yet.
3. Wait for my explicit "ok", then apply.
4. Re-sync `body_hash` on every body you touched.
5. Append to `kb/log.md`: `## [DD-MM-YYYY] maintain | <n> repairs (<breakdown>)`.
6. End with `git diff --stat`. Wait for approval before committing.

## Current state

Latest lint report:
!`ls -1t "${CLAUDE_PROJECT_DIR:-.}/kb/reports"/*_lint.md 2>/dev/null | head -1 || echo "(no lint report — run /lint first)"`

Acknowledged findings:
!`tail -10 "${CLAUDE_PROJECT_DIR:-.}/kb/lint-ack.md" 2>/dev/null || echo "(no ack file)"`

Git status:
!`git -C "${CLAUDE_PROJECT_DIR:-.}" status --short 2>/dev/null`
