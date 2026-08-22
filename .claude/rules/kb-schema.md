---
paths:
  - "kb/**/*.md"
---

# KB writing conventions

Applies whenever you touch a file under `kb/`. Full schema, page templates (§3)
and the Ingest / Query / Lint / Bootstrap / Maintain workflows (§4) live in
`kb/AGENTS.md` — read it before any Ingest, Lint, Maintain or Bootstrap run. This rule is the subset that
applies to *every* kb edit, so it doesn't have to be looked up each time.

## Naming and dates

- Files: `snake_case.md`. Decisions: `decisions/YYYY-MM-DD_<slug>.md`.
- **Filenames use ISO `YYYY-MM-DD`** (sortable). **Displayed dates use
  `DD-MM-YYYY`** (e.g. `21-05-2026`). These two are not interchangeable.
- Amounts carry currency and cadence: `$1,200/mo`.

## Style

- Third person, factual, neutral. Short sentences, bullets over prose.
- Link liberally — every entity mention becomes `[[...]]`.
- Every claim cites its source via `[[raw/...]]`.
- Don't speculate. If the source is ambiguous, write "unclear from source" and
  cite it. Flag contradictions between sources — never silently resolve them.

## Images

Save screenshots/diagrams/scans to `kb/images/<descriptive_name>.<ext>` and
reference as `![alt](../images/<name>.ext)`. **Never reference an image from
`raw/` directly** — `raw/` is gitignored and prunable, so the link would rot.

## Never destroy what a human wrote

- **`kb/raw/` is immutable.** Never edit, rename, re-date or delete a source. A
  correction is a new file next to the old one.
- **Check `body_hash` before touching a page body — before *any* edit, a
  deterministic repair included.** Mismatch means a human edited it: report
  `deferred: manual-edit`, offer a diff, and leave that page alone. An absent hash
  means "never hashed", not "hand-edited". Re-sync the hash on every body you do
  rewrite — **and only on those.** Re-syncing a hash that was already mismatched
  deletes the one signal saying the page belongs to the human.
- **Write only inside `<!-- kb:generated:start ... -->` blocks** in part-generated
  files such as `index.md`. Everything outside them is human territory.
- **A human correction needs a tombstone to survive** — check `alias_denials:`
  before writing an alias, or the next pass silently re-attaches it.
- **A name that doesn't earn a page goes to `kb/items.md`**, not into a stub page
  and not into the bin.
- **Quoting `raw/` verbatim is default-deny** — no `classification:`, no quote.

## Every edit that adds an entity

1. Update `index.md` (one line per page, grouped by category, keep under 500 lines).
2. Append to `log.md` — append-only, parseable prefix:
   `## [DD-MM-YYYY] <type> | <summary>` where type ∈ ingest · decision · lint ·
   maintain · refactor · note.
3. `log.md` is written by parallel sessions too — **re-read it immediately before
   appending**, not at session start.

## Non-goals

- Don't re-summarize `raw/` verbatim — compress and structure.
- Don't create pages for ephemeral things (a single meeting, a one-off email) —
  fold them into existing entity pages.
- Prefer updating an existing page over creating a new one.

## Permissions

`kb/` docs are LLM-facing: edit them directly without asking for confirmation.
The approval gates of the mutating workflows (`/ingest`, `/bootstrap`) still
apply, and the commit cadence is the owner's call.
