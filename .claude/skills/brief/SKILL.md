---
name: brief
description: Query the KB about a person, client, contract, vendor, process, or decision. Synthesis with citations that also logs unmet demand to kb/gaps.md. Follows kb/AGENTS.md §4.2.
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
   `single-source-demand` if the answer rested on a one-source page that keeps being asked
   about, `repeat-weak` if the same question landed on a thin page again. Bump the count
   and `last asked` on an existing row instead of duplicating it. Informational only — it
   never blocks the answer. If I later correct the answer as stale or wrong, that is a gap
   too: add or bump the row in the same turn.
7. **Weigh a page by what its frontmatter and markers say about it**, and tell me: prefer
   pages that aren't drafts or blocked on me (`kb/hitl.md`), prefer pages with more than
   one source, treat `sources: 0` stubs (§4.5 repair 3) as pointers
   rather than evidence, and name every `sources: 1` page and every
   `<!-- kb-auto: single-source | unverified | contradicted | source-degraded -->` marker
   you relied on. A synthesis that hides how thin its inputs were gets trusted like a thick
   one.
8. At the end, offer to file the synthesis back into the wiki if it's valuable enough to persist.

## Known gaps

!`tail -12 "${CLAUDE_PROJECT_DIR:-.}/kb/gaps.md" 2>/dev/null || echo "(no gaps ledger)"`

## Index snapshot

!`head -80 "${CLAUDE_PROJECT_DIR:-.}/kb/index.md" 2>/dev/null`
