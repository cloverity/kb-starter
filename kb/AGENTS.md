# AGENTS.md — KB Schema & Workflows for LLM Agents

This file is the contract between the human (who curates sources and reads) and the LLM agent (who writes and maintains this KB). Read it fully before any Ingest, Lint, or Bootstrap operation.

---

## 1. Purpose

This KB is <Company>'s operational memory: people, processes, clients, contracts, projects, decisions, vendors, policies.

- **Human role:** curate sources (drop files into `raw/`, or let a connected integration deliver them), ask questions, approve compile diffs, correct misreadings.
- **LLM role:** summarize, cross-reference, maintain consistency, flag contradictions, author pages in `kb/*/`.
- **Human reads the wiki. LLM writes it.** You rarely edit wiki pages by hand.

---

## 2. Directory Schema

```
kb/
├── AGENTS.md            # this file
├── index.md             # master catalog of all wiki pages
├── log.md               # chronological append-only activity log
├── raw/                 # source docs (not in git)
│   ├── meetings/        # meeting transcripts and notes
│   ├── contracts/       # original PDFs and signed documents
│   ├── comms/           # email threads, chat exports
│   └── external/        # articles, research, clipped web pages
├── images/              # local image assets (screenshots, diagrams, contract scans)
├── people/              # one .md per person (snake_case name)
├── processes/           # how things get done
├── clients/             # per-client dossier
├── contracts/           # contract summaries (NOT originals)
├── decisions/           # ADR-style decisions
├── vendors/             # SaaS / tool subscriptions
├── policies/            # internal rules
├── projects/            # one .md per project or engagement
├── digests/             # /digest skill output (weekly/monthly summaries)
└── reports/             # /lint skill output (health check reports)
```

Add subdirectories under `raw/` for source types not covered above. Categories under `kb/` are the schema — add one only when several pages would live in it.

File naming: `snake_case.md`. Dates: `YYYY-MM-DD`.

**Images:** when a source contains relevant screenshots, diagrams, or scans, save them to `kb/images/<descriptive_name>.<ext>` and reference from wiki pages via `![alt](../images/<name>.ext)`. Never reference images from `raw/` directly — always copy to `images/` first so the reference survives `raw/` being gitignored or pruned.

---

## 3. Page Templates

Always include the header block. Include only sections that have content.

### 3.1 Person page (`people/<name>.md`)

```markdown
# <Full Name>

- **Role:** <title>
- **Contact:** <email, phone, messenger if known>
- **Started:** DD-MM-YYYY
- **Status:** active | paused | left (DD-MM-YYYY)

## Responsibilities
- ...

## Current projects
- [[projects/<project>]]

## Skills / notes
- ...

## Activity log
- [DD-MM-YYYY] <note> — [[raw/meetings/...]]

## Sources
- [[raw/...]]
```

### 3.2 Client page (`clients/<name>.md`)

```markdown
# <Client Name>

- **Primary contact:** <name, role, email>
- **Relationship started:** DD-MM-YYYY
- **Status:** active | paused | former
- **Contracts:** [[contracts/<id>]]
- **Active projects:** [[projects/<project>]]

## Summary
<2–3 sentences on who they are, what we do for them>

## Key people on their side
- ...

## History
- [DD-MM-YYYY] <milestone> — [[raw/...]]

## Open items
- ...

## Sources
- [[raw/...]]
```

### 3.3 Contract page (`contracts/<client>_<type>_YYYY.md`)

```markdown
# <Client> — <Contract type> (YYYY)

- **Parties:** <Company> ↔ <Client>
- **Signed:** DD-MM-YYYY
- **Effective:** DD-MM-YYYY → DD-MM-YYYY
- **Renewal:** auto | manual | expires
- **Renewal date:** DD-MM-YYYY
- **Original file:** [[raw/contracts/<filename>.pdf]]

## Key terms
- Scope: ...
- Payment: <terms, cadence>
- Obligations (us): ...
- Obligations (them): ...
- Termination: ...
- NDA / IP / non-compete: ...

## Risks / flags
- ...

## Related
- [[clients/<name>]]
- [[projects/<project>]]
```

### 3.4 Process page (`processes/<name>.md`)

```markdown
# Process: <Name>

- **Owner:** [[people/<name>]]
- **Last reviewed:** DD-MM-YYYY

## When to use
<trigger / situation>

## Steps
1. ...
2. ...

## Tools involved
- ...

## Gotchas
- ...
```

### 3.5 Decision page (`decisions/YYYY-MM-DD_<slug>.md`)

```markdown
# <Decision title>

- **Date:** DD-MM-YYYY
- **Status:** proposed | accepted | superseded (→ [[decisions/...]])
- **Deciders:** [[people/...]]

## Context
<what problem / choice>

## Decision
<what we chose>

## Alternatives considered
- ...

## Consequences
- ...

## Sources
- [[raw/meetings/...]]
```

### 3.6 Vendor page (`vendors/<name>.md`)

```markdown
# <Vendor / Tool>

- **Category:** <SaaS / service / infra>
- **Monthly cost:** $X / yearly $Y
- **Renewal:** DD-MM-YYYY (auto)
- **Account owner:** [[people/<name>]]
- **Login:** <vault reference, not raw credentials>

## What we use it for
- ...

## Alternatives evaluated
- ...
```

### 3.7 Policy page (`policies/<name>.md`)

```markdown
# Policy: <Name>

- **Applies to:** everyone | <specific group>
- **Last updated:** DD-MM-YYYY
- **Owner:** [[people/<name>]]

## Rule
...

## Rationale
...
```

### 3.8 Project page (`projects/<name>.md`)

```markdown
# <Project Name>

- **Client:** [[clients/<name>]]
- **Status:** active | paused | done (DD-MM-YYYY)
- **Owner:** [[people/<name>]]
- **Contract:** [[contracts/<id>]]

## Goal
<what this project delivers>

## Team
- [[people/...]]

## Timeline
- [DD-MM-YYYY] <milestone> — [[raw/...]]

## Open items
- ...

## Sources
- [[raw/...]]
```

---

## 4. Workflows

### 4.1 Ingest (new source → wiki)

Triggered by: "file this", or dropping a file into `raw/`.

1. **Identify** the source (type, date, parties involved).
2. **Ensure** it's saved to the correct `raw/<type>/` subdir. If not yet there, save it with a descriptive filename.
3. **Discuss takeaways with the human FIRST** — before writing any wiki file, produce a short summary: "I see this is X, it touches Y, Z, W pages, my plan is A. OK to proceed?" Wait for approval.
4. **Compile:**
   - Create or update relevant wiki pages (expect 5–15 files touched per source).
   - Each claim cites the source via `[[raw/...]]`.
   - Use the templates in §3.
   - Prefer updating existing pages to creating new ones.
5. **Update `index.md`** if new entities were introduced.
6. **Append to `log.md`** with:
   ```
   ## [DD-MM-YYYY] ingest | <one-line summary>
   Source: [[raw/...]]
   Touched: [[people/x]], [[clients/y]], [[contracts/z]]
   Notes: <any open questions or flags>
   ```
7. **Show the diff** and wait for human approval before suggesting a commit.

### 4.2 Query (answer from the wiki)

Triggered by: "brief me on X", or any factual question.

1. **Read `index.md`** to locate relevant pages.
2. **Read those pages** (not just excerpts — full files, they're small).
3. **Read the last 10–20 entries of `log.md`** matching the subject.
4. **Synthesize** the answer with inline citations `[[kb/path]]`.
5. **Flag gaps:** if the wiki doesn't have enough info, say so explicitly — don't fill in from training data.
6. **File back valuable findings:** if the query produced a useful synthesis not already in the wiki, offer to add it as a new page or extend an existing one.

### 4.3 Lint (periodic maintenance)

Triggered by: "lint", "health check", or a weekly cadence.

Run all checks and produce a report. Don't auto-fix — propose, wait for approval.

Checks:

1. **Contradictions** — two pages stating different facts about the same entity.
2. **Stale people** — anyone in `people/` with no mention in `log.md` for 60+ days; status still "active"?
3. **Expired contracts** — renewal date passed; does `status` reflect it?
4. **Upcoming renewals** — renewal within 30 days; is there a flag in `index.md`?
5. **Orphan pages** — pages with no backlinks from any other page.
6. **Broken links** — `[[...]]` pointing to non-existent pages.
7. **Missing cross-references** — page A mentions entity B by name but doesn't link to `[[B]]`.
8. **Unsourced claims** — pages with content but no `Sources:` section.
9. **Data gaps** — a `client.md` that references a contract that doesn't exist as a page.

Output format:
```
## Lint report — DD-MM-YYYY

### Contradictions (2)
- ...

### Stale (5)
- ...

...
```

### 4.4 Bootstrap (first-time compile of a batch)

Triggered by: "bootstrap" or "compile everything in raw/".

1. List everything in `raw/` by type.
2. **Discuss plan with human:** "I see N meetings, M contracts, K emails. I'll process meetings first (most structured signal), then contracts, then emails. Expect to create ~X new pages."
3. Process sources **one at a time** following §4.1, but batch-commit at the end.
4. After all sources processed, run §4.3 Lint.
5. Produce a bootstrap report with counts.

---

## 5. Writing style for wiki pages

- Third person, factual, neutral tone.
- Short sentences. Bullet lists over prose.
- Link liberally — every entity mention becomes `[[...]]`.
- Display dates: `DD-MM-YYYY` (e.g., `21-05-2026`). Filenames keep ISO `YYYY-MM-DD` (sortable).
- Amounts with currency: `$1,200/mo`.
- Don't speculate. If source is ambiguous, write "unclear from source" and cite.

---

## 6. Special files

### `index.md`
One-line summary per page, grouped by category. Keep under 500 lines. Update on every ingest that creates a new page.

### `log.md`
Append-only chronological. Parseable prefix:
```
## [DD-MM-YYYY] <type> | <summary>
```
Types: `ingest`, `decision`, `lint`, `refactor`, `note`.

---

## 7. Non-goals

- Don't re-summarize `raw/` verbatim — compress and structure.
- Don't create wiki pages for ephemeral things (single meeting notes, one-off emails) — fold them into existing entity pages.
- Don't chain-import: if you're reading this file, you don't also need to read every wiki page "just in case".
