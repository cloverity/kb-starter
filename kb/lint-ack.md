# Lint acknowledgements

Advisory lint findings that are known and accepted. Read by the Lint workflow
(`kb/AGENTS.md` §4.3).

Lint reports accumulate findings that are true by construction and that nobody will
ever act on. Left in the report they drown the real ones; deleted from the checks they
come back. Acknowledging is the third option.

Rules:

- **Only advisory checks can be acknowledged. Structural ones are exactly the checks
  typed `structural` in the §4.3 table** — read the table, do not work from a list
  copied here, because a copy drifts and the first check it loses becomes ackable.
  Structural findings mean the KB is wrong, not merely untidy.
- Scope is either `check-name` (every page) or `check-name:kb/path/page.md` (one page).
- **Acks are display-only. Counts and the health line are computed BEFORE acks are
  applied.** An acked finding moves to the report's collapsed "Acknowledged" section
  and is still counted there. **Acknowledging never flatters the report** — the moment
  it does, this file becomes the place findings go to die.
- Every row needs a reason. "Noisy" is not a reason.
- `maintain` (§4.5) may drop rows whose target page no longer exists; nothing else.
- Dates: `DD-MM-YYYY`.

---

| scope | reason | acked |
|---|---|---|
