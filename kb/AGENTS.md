# AGENTS.md — KB Schema & Workflows for LLM Agents

This file is the contract between the human (who curates sources and reads) and the LLM agent (who writes and maintains this KB). Read it fully before any Ingest, Query, Lint, Maintain, or Bootstrap operation.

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
├── items.md             # candidate ledger — weak refs, merge candidates, ambiguous mentions
├── gaps.md              # demand vs coverage — questions the KB could not answer
├── rejections.md        # rejected drafts + the reason, bound to the page
├── lint-ack.md          # acknowledged advisory lint findings (display-only)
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

**`raw/` is immutable.** Agents never modify, rename, reformat, re-date or delete anything under `kb/raw/` — a source an agent can rewrite is no longer evidence, and every page citing it becomes unverifiable. A corrected source is a *new* file next to the old one. All derived state belongs in wiki pages and the four ledgers.

**The four ledgers are working state, not wiki pages.** `items.md`, `gaps.md`, `rejections.md` and `lint-ack.md` are advisory, agent-maintained and regenerable. They are never cited as a source, never linked from a wiki page as fact, and never hand-curated as if they were content. Details in §6.

**Images:** when a source contains relevant screenshots, diagrams, or scans, save them to `kb/images/<descriptive_name>.<ext>` and reference from wiki pages via `![alt](../images/<name>.ext)`. Never reference images from `raw/` directly — always copy to `images/` first so the reference survives `raw/` being gitignored or pruned.

---

## 3. Page Templates

Always include the header block. Include only sections that have content.

### 3.0 Frontmatter (every wiki page)

Every page under `kb/<category>/` opens with a YAML block above its `# Title`. The
templates in §3.1–3.8 show the body only — this block is implied on all of them, and
is written in one place here so it does not drift across eight copies.

```yaml
---
generated: agent            # agent | human | mixed — who wrote the body
body_hash: 9f2c41ab77de     # sha256 of the body below this block, first 12 hex chars
sources: 3                  # how many distinct raw/ sources back this page
classification: internal    # public | internal | confidential | restricted
aliases: [Acme Ltd, ACME]   # other surface forms of this entity
alias_denials: [Acme Corp]  # aliases a human removed — never re-attach these
---
```

Why each field exists — none of them are decoration:

- `generated` + `body_hash` — **hand-edit protection** (§4.1 step 4). Without them the
  next ingest that touches a page silently overwrites the paragraph the human wrote.
- `sources` — a *reading* agent must be able to judge how far to trust a page without
  opening its sources. `sources: 1` means "one witness"; a briefing can filter on it.
- `classification` — quoting `raw/` verbatim is default-deny (§4.1 step 5). No
  classification, no quoting. What each level actually permits — an enum with no semantics
  has two readings, and the permissive one leaks contract rates into a digest:

  | level | verbatim quoting from `raw/` onto this page | may this body leave the KB (digest, export, email, published page)? |
  |---|---|---|
  | `public` | yes | yes |
  | `internal` | yes | inside the company only — never to a client or a third party |
  | `confidential` | only the terms the page exists to record (dates, scope, obligations) — never rates, prices, bank details or personal identifiers | no; summarise instead, naming no figures |
  | `restricted` | no — paraphrase only, and cite the source | no, in any form |

  The **target page's** level governs, not the source's. A body assembled from several
  pages carries the strictest level among them.
- `aliases` / `alias_denials` — deterministic link repair (§4.5) and denial tombstones
  (§4.1 step 6).

Only `generated` is mandatory. **Omit a field rather than guessing its value** — an
absent field means "unknown", never "no". In particular an absent `body_hash` means
"never hashed", not "hand-edited" (§4.1 step 4).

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
2. **Ensure** it's saved to the correct `raw/<type>/` subdir. If not yet there, save it with a descriptive filename. **From that moment the file is immutable** (§2) — a correction is a new file, never an edit in place.
3. **Discuss takeaways with the human FIRST** — before writing any wiki file, produce a short summary: "I see this is X, it touches Y, Z, W pages, my plan is A. OK to proceed?" Wait for approval.
4. **Check hand-edit protection on every page you are about to rewrite.**
   - Recompute the sha256 of the body below the frontmatter and compare it with `body_hash`.
   - **Mismatch ⇒ a human edited this page ⇒ do not overwrite it.** Report it in the run
     summary as `deferred: manual-edit — <path>` and offer the intended change as a diff
     for the human to apply. **Never skip it silently** — a silent skip is
     indistinguishable from "nothing to do", so the change is simply lost.
   - **An absent or empty `body_hash` means "never hashed", NOT "hand-edited."** Treat
     the page as writable and set the hash on write. Conflating the two makes every page
     in the KB look hand-edited and stops ingest dead.
   - **Every write that legitimately rewrites a body re-syncs `body_hash` in the same
     edit** — auto-fixes from §4.5 included. A rewrite that forgets the hash marks its own
     page hand-edited forever. The converse is just as binding: **re-sync only a body you
     just wrote.** Touching a hash that was already mismatched when the run began deletes
     the human's do-not-overwrite signal, and no workflow may do it (§4.5).
5. **Compile:**
   - **Read `rejections.md` for every page you are about to draft, before drafting it.** If
     that page has an `open` or `escalated` row, the reason and the rejected body are inputs
     to this draft — a rejection nobody reads produces the same draft again. A page with an
     `escalated` row is not re-drafted at all until the human clears it.
   - Create or update relevant wiki pages (expect 5–15 files touched per source).
   - Each claim cites the source via `[[raw/...]]`.
   - Use the templates in §3, including the §3.0 frontmatter.
   - Prefer updating existing pages to creating new ones.
   - **A named reference that does not meet the bar for its own page goes to `kb/items.md`
     as a `weak-ref` row.** Those are the only two outcomes: a page, or a candidate row.
     Dropping it loses evidence; a one-line stub page adds noise and pretends to knowledge
     that isn't there.
   - **Annotate what you are unsure of, inline** (§5, Annotations). A claim resting on one
     source, unconfirmed against it, or conflicting with another page carries a
     `<!-- kb-auto: ... -->` marker at the point it appears — not in a footnote nobody reads.
   - **Quoting a source verbatim is default-deny.** Copy exact wording out of `raw/` into a
     wiki page only when the target page carries a `classification:` that permits it.
     **When `classification:` is missing, stop and ask — never fall back to permissive.**
     This KB holds contract prices, rates and bank details; a permissive default leaks them
     the first time it is wrong, and a leak cannot be un-leaked.
6. **Aliases and tombstones:**
   - Record the surface forms you actually saw in the source in `aliases:` on the entity
     page. Most entities have several — legal name, trading name, abbreviation, a
     second-language spelling — and links break on the drift between them.
   - **Check `alias_denials:` before writing any alias.** If a human removed it once, it
     stays removed. Extraction is non-deterministic, so without a tombstone the next ingest
     re-attaches the wrong alias and the human's correction is undone in silence.
   - Generalised: **any human correction to agent-generated structure needs a tombstone, or
     the next pass undoes it.** This includes `classification:`.
   - **Aliases are weak evidence and never merge authority.** Two pages sharing an alias
     produce a `merge-candidate` row in `kb/items.md` — a human decides, not the ingest.
7. **Update `index.md`** if new entities were introduced — writing only inside the generated
   blocks (§6), never over the human's notes around them.
8. **Close the gaps this source filled.** Scan `gaps.md` for rows the pages you just wrote
   now answer; delete each such row and name it in the `log.md` entry (§6, `gaps.md`).
   A ledger that only ever grows is read once and then never again, and the backlog it was
   built to rank becomes noise.
9. **Append to `log.md`** with:
   ```
   ## [DD-MM-YYYY] ingest | <one-line summary>
   Source: [[raw/...]]
   Touched: [[people/x]], [[clients/y]], [[contracts/z]]
   Notes: <any open questions or flags>
   ```
10. **Show the diff** and wait for human approval before suggesting a commit. The run summary
    lists separately: pages written, `items.md` rows added, `gaps.md` rows closed, and
    everything `deferred: manual-edit`.
11. **On rejection, record it.** If the human rejects a page's draft, add a row to
    `rejections.md` — date, page, reason, the rejected body (path or excerpt), `status: open`
    — before re-attempting anything. Nothing else writes that file, so a rejection that goes
    unrecorded is a rejection the next pass cannot learn from and the circuit breaker
    (§6) can never count.

### 4.2 Query (answer from the wiki)

Triggered by: "brief me on X", or any factual question.

1. **Read `index.md`** to locate relevant pages.
2. **Read those pages** (not just excerpts — full files, they're small).
3. **Read the last 10–20 entries of `log.md`** matching the subject.
4. **Synthesize** the answer with inline citations `[[kb/path]]`.
5. **Flag gaps:** if the wiki doesn't have enough info, say so explicitly — don't fill in from training data.
6. **Log the demand in `kb/gaps.md`.** This is the only way the KB learns what it does not
   know, instead of waiting for the human to happen to notice:
   - the question returned **nothing** → add or bump a `zero-result` row;
   - the answer rested on a **single-source page that keeps being asked about** → add or
     bump a `single-source-demand` row;
   - the same question landed on a **thin page for the second time** → add or bump a
     `repeat-weak` row.

   Bump `asked` and `last asked` on an existing row rather than adding a duplicate — the
   count is the signal. `gaps.md` is informational and **never blocks an answer**; it is the
   raw material for the "what the KB does not know" section of any periodic review.
7. **File back valuable findings:** if the query produced a useful synthesis not already in the wiki, offer to add it as a new page or extend an existing one.

### 4.3 Lint (periodic maintenance)

Triggered by: "lint", "health check", or a weekly cadence.

Lint **reports**; it never repairs. Deterministic repair is a separate workflow (§4.5) —
a report nobody acts on rots, and a fixer that uses judgement corrupts.

Every check is typed **structural** or **advisory**, and declares whether §4.5 can fix it:

| # | Check | Type | Auto-fixable |
|---|---|---|---|
| 1 | **Contradictions** — two pages stating different facts about the same entity | structural | no |
| 2 | **Stale people** — in `people/`, no mention in `log.md` for 60+ days, status still `active` | advisory | no |
| 3 | **Expired contracts** — renewal date passed; does `status` reflect it? | structural | no |
| 4 | **Upcoming renewals** — within 30 days; flagged in `index.md`? | structural | yes (`index-flags` refresh, §4.5 repair 5) |
| 5 | **Orphan pages** — no backlinks from any other page | advisory | no |
| 6 | **Broken links** — `[[...]]` pointing at a page that does not exist | structural | yes (via `aliases:`) |
| 7 | **Missing cross-references** — page A names entity B but doesn't link `[[B]]` | advisory | no |
| 8 | **Unsourced claims** — content with no `Sources:` section citing `[[raw/...]]` | structural | no |
| 9 | **Data gaps** — a page references an entity that has no page | structural | yes (stub) |
| 10 | **Hand-edit drift** — `generated: agent`, the page *has* a `body_hash`, and it does not match the body. An absent hash is "never hashed" (§3.0) and is **not** a finding | structural | no |
| 11 | **Missing classification** — a page quoting `raw/` with no `classification:` | structural | no |
| 12 | **Stale candidates** — `items.md` rows untouched for 90+ days | advisory | no |

- **The two columns are independent axes.** Type answers "how bad is this?"; auto-fixable
  answers "can a rule repair it without judgement?" A structural finding may well be
  auto-fixable — checks 4, 6 and 9 are — and an advisory one may need a human. Do not read
  `structural` as "only a human can fix this", or the deterministic repairs §4.5 is capable
  of stop being applied to the findings that matter most.
- **Structural findings can never be acknowledged away.** They mean the KB is wrong, not
  merely untidy.
- **Advisory findings can be acknowledged** in `kb/lint-ack.md`, as `check-name` (all pages)
  or `check-name:kb/path/page.md` (one page), each with a one-line reason and a date.
- **Acks are display-only. Counts and the health line are computed BEFORE acks are
  applied.** An acked finding moves to a collapsed "Acknowledged" section of the report and
  is still counted there. **Acknowledging never flatters the report** — the moment it does,
  the ack list becomes the place findings go to die, and the whole report stops being read.
- **A per-check heading count is the pre-ack total too**, with the acked share named in the
  heading — `#### Orphan pages (5, 2 acknowledged below)` — so the printed bullets and the
  number never silently disagree.

Two correctness rules for the scanners themselves, both of them bugs before they were rules:

- **Mask fenced and inline code before scanning page content.** JSON, YAML or shell inside a
  fence otherwise gets reported forever as a malformed link or a missing image, and the
  finding can never be fixed because it isn't real.
- **"Case-insensitive" is a bug unless it says which case-folding.** Every name match, dedup
  and alias comparison uses explicit Unicode casefolding, never ASCII lowercasing — ASCII
  lowercasing does nothing to Cyrillic, Greek or Turkish text, so the check silently passes
  and finds nothing.

Output format:
```
## Lint report — DD-MM-YYYY

Health: <n> open findings (<s> structural, <a> advisory) · <k> acknowledged (counted above)

### Structural (s)

#### Broken links (3)
- ...

#### Expired contracts (1)
- ...

### Advisory (a)

#### Orphan pages (5, 2 acknowledged below)
- ...

<details>
<summary>Acknowledged (k) — counted in the totals above, listed here for reference</summary>

- `orphan-page:kb/people/x.md` — intentionally standalone (ack 12-03-2026)

</details>
```

### 4.4 Bootstrap (first-time compile of a batch)

Triggered by: "bootstrap" or "compile everything in raw/".

1. List everything in `raw/` by type.
2. **Discuss plan with human:** "I see N meetings, M contracts, K emails. I'll process meetings first (most structured signal), then contracts, then emails. Expect to create ~X new pages."
3. Process sources **one at a time** following §4.1, but batch-commit at the end.
4. After all sources processed, run §4.3 Lint.
5. Produce a bootstrap report with counts.

### 4.5 Maintain (deterministic repair)

Triggered by: "maintain", "fix what lint found", or a lint report carrying auto-fixable
findings.

Lint reports, maintain repairs, and they are deliberately two workflows: a report-only KB
accumulates small breakage nobody ever clears, while a repairer that is allowed to use
judgement quietly destroys information.

**Check `body_hash` BEFORE touching a page — this rule outranks every repair below.**
Recompute the body sha256 and compare it with `body_hash` *first*, on every page a repair
would edit. **Mismatch ⇒ skip the page entirely** and report it as
`deferred: manual-edit — <path>`; repair nothing on it, and above all do not re-sync its
hash. That mismatch is the human's only signal that the page is hand-edited. A run that
fixes a link on such a page and then re-syncs the hash erases the signal, relabels the
human's paragraph as agent content, and the next ingest overwrites it — the repair costs
more than the broken link it fixed. An absent or empty `body_hash` is "never hashed", not
"hand-edited": the page is repairable, and the repair sets the hash.

**Maintain performs only deterministic, auditable repairs** — each one a rule a human could
have applied by hand and verified in the diff:

1. Repair a broken `[[link]]` when the target resolves through an `aliases:` entry — and
   only then. No fuzzy matching, no nearest-neighbour guessing.
2. Normalise link form to `[[canonical/path|Surface form]]`.
3. Create a stub for a link target that check 9 says should exist: frontmatter,
   `sources: 0`, the backlink, and nothing invented.
4. Re-sync `body_hash` **only on a body this run itself rewrote**, in the same edit
   (§4.1 step 4). Never on a hash that was already desynced when the run started — that is
   hand-edit drift, it is a structural lint finding for a human, and "fixing" it is how the
   protection gets erased. If you did not write the body, you do not touch its hash.
5. Refresh the `index-flags` generated block in `index.md` (§6) from its declared inputs.
6. Drop `kb/lint-ack.md` entries whose target page no longer exists.

**Always `--dry-run` first: show the full diff, apply only after approval.**

**Forbidden in maintain.** Every one of these needs a human, and a deterministic tool doing
it silently is exactly how a KB loses information it cannot get back:

- merging two pages (aliases are weak evidence, never merge authority — §7);
- rewriting, reordering or "improving" prose;
- resolving a contradiction between two pages;
- promoting, closing or rewriting rows in `kb/items.md`, `kb/gaps.md` or `kb/rejections.md` (the only ledger row maintain may remove is repair 6);
- deciding or changing a `classification:`;
- touching anything under `raw/`.

If a repair requires a decision, it is not a maintain repair — leave it for lint to report.

---

## 5. Writing style for wiki pages

- Third person, factual, neutral tone.
- Short sentences. Bullet lists over prose.
- Link liberally — every entity mention becomes `[[...]]`.
- Display dates: `DD-MM-YYYY` (e.g., `21-05-2026`). Filenames keep ISO `YYYY-MM-DD` (sortable).
- Amounts with currency: `$1,200/mo`.
- Don't speculate. If source is ambiguous, write "unclear from source" and cite.

### Annotations (`kb-auto`)

Agent-written content carries typed trust markers as HTML comments — invisible in rendered
markdown, visible in the editor and to every agent that later reads the page:

```
<!-- kb-auto: single-source — cross-reference before relying on this -->
<!-- kb-auto: unverified — claim not confirmed against the cited source -->
<!-- kb-auto: contradicted — conflicts with [[other/page]] -->
<!-- kb-auto: source-degraded — source was truncated or OCR-poor; treat as unreliable -->
```

- **Categorical only — never a confidence number.** A self-reported `0.73` is noise dressed
  as precision; `single-source` is a fact the reader can act on.
- Keep `source-degraded`: it is a *process* failure, not a content one, and it tells the
  reader the page is untrustworthy for a reason that has nothing to do with what it says.
- **One strip rule, applied in one place.** Annotations are removed from any body that
  leaves the KB — a digest, a report, an email, a published page. Strip them in more than
  one place and one of those copies will eventually leak them.
- **That one place is the export step of the workflow that emits the body**, immediately
  before it is written out or handed over — in this template, `/digest` (its save step) and
  any report or message assembled from page bodies. A new export path calls this same rule
  at its own export step; it never re-implements stripping earlier in the pipeline, and it
  never strips inside the KB, where the markers are the point.

---

## 6. Special files

### `index.md`
One-line summary per page, grouped by category. Keep under 500 lines. Update on every ingest that creates a new page.

### `log.md`
Append-only chronological. Parseable prefix:
```
## [DD-MM-YYYY] <type> | <summary>
```
Types: `ingest`, `decision`, `lint`, `refactor`, `maintain`, `note`.

### Generated blocks

A file that is part machine-maintained and part hand-written marks the machine's territory
explicitly:

```
<!-- kb:generated:start name="index-clients" -->
...regenerated content...
<!-- kb:generated:end -->
```

**Only the named block is replaced. Everything outside it is human territory and survives
verbatim.** A block that does not exist yet is appended, never inferred. Without the
markers, one regeneration of `index.md` eats the routing notes a human added to it — and
nobody notices until the day they need them.

**The `index-flags` block is derived, and §4.5 owns it** (repair 5). Its inputs are exactly
three, all of them deterministic and all of them living elsewhere:

- contracts whose `Renewal date:` falls within the next 30 days (lint check 4);
- `rejections.md` rows with `status: escalated`;
- contradictions reported by lint check 1 that are still open.

Nothing is authored into this block by hand or by judgement, so refreshing it is idempotent
and loses nothing. Time — not ingest — is what makes a renewal fall due, so an ingest-only
owner would leave check 4 permanently unresolvable: nobody may edit inside a generated
block by hand, and lint only reports.

### `items.md` — candidate ledger

Named references that are real but do not yet deserve a page. Three distinct kinds of
uncertainty, deliberately kept apart because they need different human decisions:

| kind | meaning |
|---|---|
| `weak-ref` | a named entity evidenced in a source, with too little content for a page |
| `merge-candidate` | two pages or labels that may be the same entity — a human decides |
| `ambiguous` | a mention that could resolve to two or more existing entities |

Row format: `kind | name | seen in | first seen | last seen | note`.

- A `merge-candidate`'s key is the **normalised pair, sorted alphabetically**, so re-running
  ingest dedups to a single row regardless of the order sources were processed in.
- **Advisory and regenerable — never hand-curated like a wiki page.** Every row ends one of
  two ways, and both delete it.
- **Promotion:** once a row has accumulated enough evidence, create the page, delete the
  row, and log the promotion in `log.md`. Promotion is a human call — §4.5 must not do it.
- **Closing without promotion mirrors it: delete the row, and log the reason in `log.md`**
  (`## [DD-MM-YYYY] note | items: closed <name> — <reason>`). There is no status column, so
  a "closed" row left in the table is indistinguishable from an open one and lint check 12
  reports it as stale forever. Closing is a human call too.

### `gaps.md` — demand vs coverage

What the KB was asked and could not answer well, written by §4.2. Row kinds: `zero-result`,
`single-source-demand`, `repeat-weak`. Row format:
`kind | question / topic | asked (count) | first asked | last asked | note`.

Informational only — it never blocks an answer. Its job is to turn "the KB didn't know that"
from a passing annoyance into a counted, rankable backlog of what to source next.

**A row closes when the KB gains a page that answers it** — delete the row and name it in
the `log.md` entry of the ingest that filled it (§4.1 step 8). Nothing else closes a row;
demand that is still unmet stays counted. A ledger that is only ever appended to stops
ranking anything and is soon skipped, which costs the file its whole reason to exist.

### `rejections.md` — rejected drafts

Newest first. Row format: `date | page | reason | rejected draft | status`.

- When a draft is rejected with a reason, the reason is stored **on that page's record**,
  not only in the session, and is fed to the next attempt at the same page. Store the
  rejected body with it (a path or an excerpt) so the next pass can see *what* was wrong,
  not merely *that* something was.
- **Written by §4.1 step 11, read by §4.1 step 5.** Both halves are mandatory: a file nothing
  writes cannot count to three, and a file nothing reads teaches the next pass nothing.
- **Circuit breaker: after three rejections of the same page with no approval in between,
  stop retrying.** Set the row's `status` to `escalated`, say so to the human in the run
  summary, and — because a session ends — carry it into the KB itself: the `escalated` row
  is one of the three inputs of the `index-flags` block in `index.md` (§6, Generated
  blocks), which is where this template keeps everything needing a human. Do not re-draft
  that page until the human clears the row. Repeated failure is a signal to escalate, not a
  licence to burn more attempts on the same misunderstanding.
- **`status: resolved` means a later draft of that page was approved** — nothing else sets
  it, and it is set at the moment of approval, on every `open` or `escalated` row for that
  page. Approval is the only evidence that the misunderstanding is over; a row nobody
  resolves makes the fourth honest attempt look like a fourth failure.

### `lint-ack.md` — acknowledged advisory findings

See §4.3. Structural findings can never be acked, and acks are display-only: they move a
finding into the report's "Acknowledged" section without changing a single count.

---

## 7. Quality principles for AI agents

The seven rules the rest of this file is an application of. When a situation is not covered
above, decide by these.

1. **Prefer deterministic, auditable cleanup over broad LLM-driven merging.** A wrong
   deterministic fix is visible in a diff and revertible; a wrong merge is a silent,
   unrecoverable loss of a page.
2. **Aliases are weak evidence, never automatic merge authority.** Two things sharing a name
   is the beginning of a question, not the answer to it.
3. **Keep extraction language-agnostic.** No hard-coded English or Ukrainian word lists, no
   ASCII-only case handling — the first bilingual source turns every such rule into a silent
   no-op rather than a visible error.
4. **Preserve a weak reference as a candidate rather than generating an unsupported page.**
   A row in `items.md` costs nothing; a thin page pretends to knowledge the KB does not have
   and will be cited as if it did.
5. **`raw/` is immutable; all generated state belongs in wiki pages and ledgers.** Evidence
   you can edit is not evidence.
6. **A human correction outranks any extraction — and needs a tombstone to survive.**
   Extraction is non-deterministic, so a plain deletion is undone by the next run.
7. **Categorical trust signals, not confidence floats.** A number invented by the model that
   produced the claim measures nothing and gets trusted anyway.

---

## 8. Known limits

- **Scale ceiling ≈ 100 source documents.** Index-based routing without embeddings holds to
  roughly that; past it `index.md` stops being a usable router and starts being a wall of
  text the model skims. Mitigation when it happens: per-directory sub-indexes
  (`kb/clients/index.md`, …) with the master index pointing at them instead of at pages.
  Recorded here so it is a known limit rather than a surprise.
- **Deferred deliberately:**
  - *Stable entity IDs* — identity as an opaque ID with names as labels attached to it.
    Highest value for a bilingual KB, but a schema-wide change that deserves its own design
    pass rather than being smuggled in here.
  - *Migrating existing pages* to the §3.0 frontmatter. New and rewritten pages carry it;
    older pages acquire it the next time an ingest legitimately touches them.
  - *Relation / graph extraction.* Relations derived from a deleted source are not garbage
    collected, so the graph rots quietly while looking healthy.

---

## 9. Non-goals

- Don't re-summarize `raw/` verbatim — compress and structure.
- Don't create wiki pages for ephemeral things (single meeting notes, one-off emails) — fold them into existing entity pages.
- Don't chain-import: if you're reading this file, you don't also need to read every wiki page "just in case".
