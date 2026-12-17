# HITL — waiting on the owner

One list, across the whole KB, of everything blocked on a decision or a personal action
of the owner. Newest first. Spec in `kb/AGENTS.md` §6.

When a row closes, switch its status to `resolved DD-MM-YYYY: <what was decided>` —
**write the decision, not just "done"**. Rows are never deleted: the decision history is
what makes this file worth reading.

**Statuses:** `open` · `wait for input` · `postponed (until DD-MM-YYYY)` ·
`resolved DD-MM-YYYY: <decision>`

Rules:

- **The row holds the ask and a link, never the state.** Detail and the entity's current
  state stay in the `Status:` line of the page the row is about (`kb/AGENTS.md` §2, "State
  lives in one place"). A row that restates state drifts from the page within a week.
- **Written by:** Ingest (a source leaves something waiting on the owner), the rejection
  circuit breaker (a page `escalated` in `rejections.md`), a maintain repair that turns out
  to need a decision, and any session that leaves something waiting on the owner.
- **When an entity closes, close every open row about it in the same edit**, with
  "see [[page]]".
- Human-facing: this is where the owner looks. The `index-flags` block in `index.md` is a
  machine-readable mirror, not a substitute.
- Dates: `DD-MM-YYYY`.

---

| # | added | what is needed from the owner | status |
|---|---|---|---|
