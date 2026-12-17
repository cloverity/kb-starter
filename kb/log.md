# Log

Append-only chronological record of everything that happened to this KB, newest first.
Maintained by the LLM — do not edit by hand.

Format — every entry starts with a parseable header line:

```
## [YYYY-MM-DDTHH:MM+HH:MM] <type> | <one-line summary>
```

The timestamp is ISO 8601 with the local UTC offset — take it from `date -Iminutes`.
`<type>` is one of: `ingest` · `decision` · `lint` · `maintain` · `refactor` · `note` ·
`bootstrap`. **Newest entries go at the top**, right below this block — never at the end
of the file. Never edit or delete old entries. Body lines are free-form, but ingest
entries should carry `Source:`, `Touched:` and `Notes:`.

---

## [2026-01-01T09:00+00:00] note | KB initialized from kb-starter template

Source: —
Touched: [[index.md]], [[log.md]]
Notes: example entry — delete it after the first real ingest.
