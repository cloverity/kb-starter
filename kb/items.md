# Items — candidate ledger

Named references that are real but do not yet deserve a page of their own.
Written by the Ingest workflow (`kb/AGENTS.md` §4.1); described in §6.

A name mentioned once in a source has exactly two honest destinations: a page, or a
row here. Dropping it loses evidence; a one-line stub page pretends to knowledge the
KB does not have. This file is that second destination.

Three kinds of uncertainty, kept apart because each needs a different decision:

| kind | meaning |
|---|---|
| `weak-ref` | a named entity evidenced in a source, with too little content for a page |
| `merge-candidate` | two pages or surface forms that may be the same entity — a human decides |
| `ambiguous` | a mention that could resolve to two or more existing entities |

Rules:

- **Advisory and regenerable.** Do not hand-curate this file as if it were a wiki page,
  and never cite it as a source. Every row ends one of two ways, and both delete it.
- A `merge-candidate`'s key is the **normalised pair, sorted alphabetically**, so
  re-running ingest dedups to one row regardless of processing order. Use Unicode
  casefolding for the normalisation — ASCII lowercasing does nothing to non-Latin text.
- **Promotion is a human call:** enough evidence ⇒ create the page, delete the row, and
  log the promotion in `log.md`. The `maintain` workflow (§4.5) must never do this.
- **Closing without promoting mirrors promotion: delete the row and log the reason** in
  `log.md` (`## [YYYY-MM-DDTHH:MM+HH:MM] note | items: closed <name> — <reason>`). This table has no
  status column, so a row kept as "closed" is indistinguishable from an open one and lint
  check 12 reports it stale forever. Closing is a human call, like promotion.
- **Every row needs real textual evidence.** Never invent an entity, and never guess what
  an abbreviation stands for — if the source does not expand it, the note says so.
- Not the same file as a to-do list (planned work) or `hitl.md` (blocked on the owner).
- Dates: `DD-MM-YYYY`.

---

| kind | name | seen in | first seen | last seen | note |
|---|---|---|---|---|---|
