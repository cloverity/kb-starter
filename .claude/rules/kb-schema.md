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
- Every claim cites its source via `[[raw/...]]`. A decision made in a working session
  cites the `log.md` entry and the commit instead — a session is a source (AGENTS.md §3.5).
- **`[[...]]` only for pages that exist in `kb/`.** Keys that live elsewhere (a Claude Code
  project-memory key, a ticket id) go in backticks, e.g. `` `memory:reference_pricing_model` ``
  — wikilink syntax on them makes the lint report them as broken links.
- **State lives in one place:** an entity's current state is its page's `Status:` line.
  `kb/hitl.md`, task trackers and digests link to the page and never restate it.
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
  `deferred: manual-edit`, offer a diff, and leave that page alone — `/maintain`
  skips the whole page, it does not fix "just the link" (AGENTS.md §4.5). An absent hash
  means "never hashed", not "hand-edited". Re-sync the hash on every body you do
  rewrite — **and only on those.** Re-syncing a hash that was already mismatched
  deletes the one signal saying the page belongs to the human.
- **Write only inside `<!-- kb:generated:start ... -->` blocks** in part-generated
  files such as `index.md`. Everything outside them is human territory.
- **A human correction needs a tombstone to survive** — check `alias_denials:`
  before writing an alias, or the next pass silently re-attaches it. Same for
  `classification:`.
- **A name that doesn't earn a page goes to `kb/items.md`**, not into a stub page
  and not into the bin.
- **Quoting `raw/` verbatim is default-deny** — no `classification:`, no quote.

## Frontmatter

`classification:` (`public` · `internal` · `confidential` · `restricted`) — default
`internal`, in doubt ⇒ `confidential` and flag it. A new key goes inside an existing
frontmatter block, never into a second one. The other §3.0 fields — `generated`,
`body_hash`, `sources`, `aliases`, `alias_denials` — **omit rather than guess**; an absent
field means "unknown", never "no". Exception: ingest always sets `sources:`.

## Waiting on the owner

Anything that starts waiting on a decision or a personal action of the owner gets a row in
`kb/hitl.md` (the ask + a link to the page). Rows are never deleted: resolve them with
`resolved DD-MM-YYYY: <what was decided>`.

## Every edit that adds an entity

1. Update `index.md` (one line per page, grouped by category, keep under 500 lines).
2. Add to `log.md` — **newest first: insert the entry at the TOP**, right below the
   format block, never at the end of the file. Never edit or delete old entries.
   Parseable prefix: `## [YYYY-MM-DDTHH:MM+HH:MM] <type> | <summary>` (ISO 8601 with
   offset, from `date -Iminutes`) where type ∈ ingest · decision · lint · maintain ·
   refactor · note · bootstrap. All seven — a type left out of a list falls out of every
   digest silently (AGENTS.md §6).
3. `log.md` is written by parallel sessions too — **re-read it immediately before
   appending**, not at session start.

## Non-goals

- Don't re-summarize `raw/` verbatim — compress and structure.
- Don't create pages for ephemeral things (a single meeting, a one-off email) —
  fold them into existing entity pages.
- Prefer updating an existing page over creating a new one.

## Permissions

`kb/` docs are LLM-facing: edit them directly without asking for confirmation —
except where a workflow sets its own approval gate (Ingest's takeaways-first step,
Maintain's dry run, Bootstrap's plan, and any rule that says stop and ask: a missing
`classification:`, an `escalated` rejection, a `deferred: manual-edit` page), which still
applies. The commit cadence is the owner's call.
