---
name: maintain
description: Apply deterministic, auditable repairs to the KB per kb/AGENTS.md §4.5 — broken links via aliases, link-form normalisation, stubs for missing targets, body_hash re-sync. Dry-run first. Never merges pages or rewrites prose.
argument-hint: "[optional scope, e.g. a lint report path or 'broken links only']"
---

You are running the **Maintain** workflow for the <Company> KB.

Scope: $ARGUMENTS

Lint reports; maintain repairs. They are separate because a report nobody acts on rots,
and a repairer that uses judgement quietly destroys information.

## FIRST, on every page a repair would touch: check `body_hash` (§4.5)

This rule outranks every repair below and is the reason this workflow is safe to run at all.

Recompute the body sha256 and compare it with `body_hash` **before** editing the page.

- **Mismatch ⇒ skip the entire page.** Repair nothing on it, and above all do **not**
  re-sync its hash. Report it as `deferred: manual-edit — <path>`.
- That mismatch is the human's only signal that the page was hand-edited. Fixing a link on
  such a page and then re-syncing the hash erases the signal, relabels the human's
  paragraph as agent content, and the next ingest overwrites it — the repair then costs far
  more than the broken link it fixed.
- An absent or empty `body_hash` means "never hashed", not "hand-edited": the page is
  repairable, and the repair sets the hash.

## Allowed repairs (kb/AGENTS.md §4.5) — nothing else

1. Repair a broken `[[link]]` **only when the target resolves through an `aliases:` entry**.
   No fuzzy matching, no nearest-neighbour guessing.
2. Normalise link form to `[[canonical/path|Surface form]]`.
3. Create a stub for a link target that a data-gap finding says should exist: §3.0
   frontmatter, `sources: 0`, the backlink, nothing invented.
4. Re-sync `body_hash` **only on a body this run itself rewrote**, in the same edit.
   **Never on a hash that was already desynced when the run started** — that is hand-edit
   drift (lint check 10), it belongs to a human, and "repairing" it destroys the very
   protection this workflow depends on. If you did not write the body, you do not touch its
   hash.
5. Refresh the `index-flags` block in `kb/index.md` from its three declared inputs
   (AGENTS.md §6, Generated blocks): contracts renewing within 30 days, `rejections.md`
   rows with `status: escalated`, open contradictions from check 1. Write inside the
   markers only. This is what makes lint check 4 resolvable by anyone at all. It is a
   machine-readable mirror — anything blocked on me still gets its row in `kb/hitl.md`.
6. Drop `kb/lint-ack.md` rows whose target page no longer exists.

## Forbidden — every one of these needs a human

- merging two pages (aliases are weak evidence, never merge authority)
- rewriting, reordering or "improving" prose
- resolving a contradiction between two pages
- promoting, closing or rewriting rows in `kb/items.md`, `kb/gaps.md` or `kb/rejections.md` (the only ledger row maintain may remove is repair 6)
- deciding or changing a `classification:`
- touching anything under `kb/raw/`

If a repair needs a decision, it is not a maintain repair. Leave it for `/lint` to report,
and if it is waiting on me, add a row to `kb/hitl.md`.

## Procedure

1. Read the latest lint report in `kb/reports/` (or run the §4.3 checks) and take only the
   findings marked auto-fixable.
2. **Verify `body_hash` on every page those findings point at, before planning any edit.**
   Drop each mismatching page from the run and list it as `deferred: manual-edit`.
3. **Dry run first:** list every intended change as a diff. Change nothing yet.
4. Wait for my explicit "ok", then apply.
5. Re-sync `body_hash` on the bodies **this run rewrote** — and only those.
6. Append to `kb/log.md`: `## [YYYY-MM-DDTHH:MM+HH:MM] maintain | <n> repairs (<breakdown>)`.
7. End with `git diff --stat`, plus the list of pages `deferred: manual-edit`. Wait for
   approval before committing.

## Current state

Latest lint report:
!`ls -1t "${CLAUDE_PROJECT_DIR:-.}/kb/reports"/*_lint.md 2>/dev/null | head -1 || echo "(no lint report — run /lint first)"`

Acknowledged findings:
!`tail -10 "${CLAUDE_PROJECT_DIR:-.}/kb/lint-ack.md" 2>/dev/null || echo "(no ack file)"`

Git status:
!`git -C "${CLAUDE_PROJECT_DIR:-.}" status --short 2>/dev/null`
