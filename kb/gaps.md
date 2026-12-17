# Gaps — demand vs coverage

What the KB was asked and could not answer well. Written by the Query workflow
(`kb/AGENTS.md` §4.2) **and by any session** in which the KB had no answer, or its answer
turned out stale or wrong (the owner corrected it); described in §6. A misreading of a
page that was right is not a gap.

Without this file the KB only learns what it does not know when someone happens to
notice twice. With it, "the KB didn't have that" becomes a counted, rankable backlog
of what to source next.

Not the same axis as a work backlog: this tracks *demand the KB failed to meet*, not
planned work. A row here becomes a task only when a human decides to go and source it.

Three row kinds:

| kind | meaning |
|---|---|
| `zero-result` | the question was asked and the KB had nothing |
| `single-source-demand` | a repeatedly queried page rests on a single source |
| `repeat-weak` | a question asked 2+ times that keeps landing on a thin page |

Rules:

- **Bump the existing row** (`asked` count and `last asked`) instead of adding a
  duplicate — the count is the whole signal.
- **A row closes when the KB gains a page that answers it.** Delete it and name it in the
  `log.md` entry of the ingest that filled the gap (§4.1 step 8). Nothing else closes a
  row — unmet demand stays counted. A ledger that only grows stops ranking anything and
  is soon skipped, which costs this file its entire purpose.
- **Informational only. This file never blocks an answer** and never gates a workflow.
- Advisory and regenerable; never cited as a source.
- Feeds the "what the KB does not know" section of any periodic review or digest.
- Dates: `DD-MM-YYYY`.

---

| kind | question / topic | asked | first asked | last asked | note |
|---|---|---|---|---|---|
