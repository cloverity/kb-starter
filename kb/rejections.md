# Rejections — rejected drafts, bound to the page

Newest first. Described in `kb/AGENTS.md` §6.

A rejection that lives only in a chat session is forgotten by the next attempt, which
then reproduces the same draft. Storing the reason **on the page's record** means the
next pass at that page reads why the last one was wrong before it starts.

Rules:

- Store the rejected body with the reason (a path or a short excerpt) so the next
  attempt can see *what* was wrong, not merely *that* something was.
- The reason is injected into the next attempt at the same page.
- **Circuit breaker: after three rejections of the same page with no approval in
  between, stop retrying.** Set `status` to `escalated` and raise it with the human
  explicitly — repeated failure is a signal to escalate, not a licence to burn more
  attempts on the same misunderstanding.
- `status`: `open` · `resolved` · `escalated`.
- Dates: `DD-MM-YYYY`.

---

| date | page | reason | rejected draft | status |
|---|---|---|---|---|
