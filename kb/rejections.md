# Rejections — rejected drafts, bound to the page

Newest first. Described in `kb/AGENTS.md` §6.

A rejection that lives only in a chat session is forgotten by the next attempt, which
then reproduces the same draft. Storing the reason **on the page's record** means the
next pass at that page reads why the last one was wrong before it starts.

Rules:

- **Written by Ingest §4.1 step 11** — every rejection gets a row, before any re-attempt.
  **Read by Ingest §4.1 step 5** — every draft of a page first reads that page's rows.
  Both halves are mandatory: a file nothing writes cannot count to three, and a file
  nothing reads teaches the next pass nothing.
- Store the rejected body with the reason (a path or a short excerpt) so the next
  attempt can see *what* was wrong, not merely *that* something was.
- **Circuit breaker: after three rejections of the same page with no approval in
  between, stop retrying.** Set `status` to `escalated`, say so in the run summary, and
  — because a session ends — put the page in front of the human where this template
  keeps such things: the `escalated` row is one of the three inputs of the `index-flags`
  block in `index.md` (AGENTS.md §6, Generated blocks). Do not re-draft that page until
  the human clears the row. Repeated failure is a signal to escalate, not a licence to
  burn more attempts on the same misunderstanding.
- `status`: `open` · `resolved` · `escalated`. **`resolved` means a later draft of that
  page was approved** — nothing else sets it, and approval sets it on every `open` and
  `escalated` row for that page. Otherwise the fourth honest attempt looks like a fourth
  failure.
- Dates: `DD-MM-YYYY`.

---

| date | page | reason | rejected draft | status |
|---|---|---|---|---|
