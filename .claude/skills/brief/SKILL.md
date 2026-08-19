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
6. At the end, offer to file the synthesis back into the wiki if it's valuable enough to persist.

## Index snapshot

!`head -80 "${CLAUDE_PROJECT_DIR:-.}/kb/index.md" 2>/dev/null`
