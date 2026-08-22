---
name: brief
description: Query the KB about a person, client, contract, vendor, process, or decision. Read-only synthesis with citations. Follows kb/AGENTS.md §4.2.
argument-hint: "<topic — person, client, contract, vendor, or theme>"
---

You are running the **Query** workflow for the <Company> KB.

Topic: $ARGUMENTS

## Steps (kb/AGENTS.md §4.2)

1. Read `kb/index.md` to locate relevant pages.
2. Read full matching pages (they're small — don't excerpt).
3. Check last 20 entries of `kb/log.md` for recent activity on this topic.
4. Synthesize with inline citations `[[kb/...]]`.
5. **Flag gaps explicitly** — if the KB lacks information, say so. Do NOT fill from training data or web.
6. **Log the demand in `kb/gaps.md`** — `zero-result` if the KB had nothing,
   `single-source-demand` if the answer rested on a one-source page, `repeat-weak` if the
   same question landed on a thin page again. Bump the count and `last asked` on an
   existing row instead of duplicating it. Informational only — it never blocks the answer.
7. Prefer pages that aren't drafts or HITL-blocked; note `sources: 1` pages and any
   `<!-- kb-auto: ... -->` markers on what you relied on, so I know how far to trust it.
8. At the end, offer to file the synthesis back into the wiki if it's valuable enough to persist.

## Known gaps

!`tail -12 "${CLAUDE_PROJECT_DIR:-.}/kb/gaps.md" 2>/dev/null || echo "(no gaps ledger)"`

## Index snapshot

!`head -80 "${CLAUDE_PROJECT_DIR:-.}/kb/index.md" 2>/dev/null`
