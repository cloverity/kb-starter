---
paths:
  - "kb/**/*.md"
---

# KB writing conventions

Applies whenever you touch a file under `kb/`. Full schema, page templates (§3)
and the Ingest / Query / Lint / Bootstrap workflows (§4) live in `kb/AGENTS.md` —
read it before any Ingest, Lint, or Bootstrap run. This rule is the subset that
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

## Every edit that adds an entity

1. Update `index.md` (one line per page, grouped by category, keep under 500 lines).
2. Append to `log.md` — append-only, parseable prefix:
   `## [DD-MM-YYYY] <type> | <summary>` where type ∈ ingest · decision · lint ·
   refactor · note.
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
