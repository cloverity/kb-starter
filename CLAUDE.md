# <Company> — Operational Knowledge Base

You are working in my company's operational knowledge base (<Company>).
All durable context lives in `kb/`. Treat it as your long-term memory.

## Navigation
- `kb/index.md` — master catalog; read first when searching for something
- `kb/log.md` — chronological activity log, newest first; read to see recent changes
- `kb/hitl.md` — everything blocked on me (decisions, personal actions); add a row whenever something starts waiting on me, and resolve rows with *what was decided*
- `kb/items.md` — candidate ledger: weak refs, merge candidates, ambiguous mentions
- `kb/gaps.md` — what the KB was asked and could not answer
- `kb/AGENTS.md` — full schema and workflows (read on demand: ingest, query, lint, maintain, bootstrap)

The four ledgers (`items.md`, `gaps.md`, `rejections.md`, `lint-ack.md`) are agent-maintained working state, not wiki pages — never cite one as a source. `gaps.md` is unmet demand, not planned work; keep any to-do list separate from it.

## Core rules
1. Before answering questions about people, clients, contracts, projects, or vendors — READ the relevant `kb/` file. Never hallucinate from memory.
2. When I paste or drop a meeting transcript, email, contract, or document — follow the **Ingest** workflow in `kb/AGENTS.md`.
3. A single source typically touches 5–15 wiki pages. That is expected, not a bug — bookkeeping is what LLMs are for.
4. Privacy: never echo national ID numbers, bank details, salaries, or full contract prices back unless I explicitly ask. **Quoting `kb/raw/` verbatim is default-deny** — no `classification:` on the target page means stop and ask, never fall back to permissive.
5. Flag contradictions between sources — don't silently resolve them.
6. When uncertain about a fact, `grep kb/` for the term. Don't guess.
7. Prefer updating existing pages over creating new ones.
8. **`kb/raw/` is immutable.** Never edit, rename, re-date or delete a source — a source you can rewrite is no longer evidence. A correction is a new file next to the old one.
9. **Never overwrite a hand-edited page — and never erase the evidence that it is one.** If a page's `body_hash` doesn't match its body, a human edited it: report `deferred: manual-edit` and offer a diff instead (AGENTS.md §4.1). Check the hash **before** editing, deterministic repairs included — a mismatch means `/maintain` skips that page entirely (§4.5) — and re-sync a hash only on a body you yourself just rewrote — re-syncing a pre-existing mismatch relabels the human's paragraph as agent content and the next ingest eats it. An absent hash means "never hashed", not "hand-edited".
10. **A human correction outranks any extraction and needs a tombstone** (`alias_denials:`) — otherwise the next ingest silently re-applies what was removed.
11. **A name that doesn't earn a page goes to `kb/items.md`**, never into a one-line stub page and never into the bin.
12. **Every KB miss goes to `kb/gaps.md`, not only through `/brief`.** Whenever, in any session, the KB had no answer, or its answer turned out stale or wrong (I correct it), append or bump a row in `kb/gaps.md` (kinds and rules at the top of that file) in the same turn. A misreading of a page that was right is not a gap. If only the query skill writes gaps, the ledger goes quiet exactly when the KB is used most.
13. **One place for state.** The state of a client, partner, vendor, project or person is written only in the `Status:` line of its KB page. Everything else points to it and never restates it: a `kb/hitl.md` row holds only the decision asked of me, a task tracker row holds the next action and its date plus a link to the page. When a task about an entity changes state anywhere (sent, paid, replied, waiting until a date, closed), update that page's `Status:` line (and timeline, if it has one) in the same turn; when the entity closes, close every open `kb/hitl.md` row about it in the same turn with "see [[page]]". Task trackers are not the source of truth for an entity's state; its page is.

## Quick commands (natural language triggers)
- "file this [thing]" → Ingest workflow (AGENTS.md §4.1)
- "brief me on X" → Query workflow (§4.2)
- "lint" / "health check" → Lint workflow (§4.3)
- "maintain" / "fix what lint found" → Maintain workflow (§4.5) — deterministic repairs only, dry-run first
- "log" → show last N entries from `kb/log.md`
- "bootstrap" → Bootstrap (§4.4) — first-time compile of a batch of raw sources

## Ingest pipeline (sources)

A source can be anything: a meeting transcript, an email thread, a contract PDF,
a slide deck a client sent, a page clipped from the web, a file dragged out of
Downloads. There is no fixed list of connectors here — whichever MCP servers or
integrations the owner has connected (a meeting-notes tool, a mail client, a
cloud drive, a task tracker, a web clipper) become the pipeline.

Two rules hold regardless of where the source came from:

1. A copy of the source lands in the matching `kb/raw/<type>/` subdirectory
   (`meetings/`, `contracts/`, `comms/`, `external/`) before anything is
   compiled from it. Add subdirectories for new source types as needed.
2. Every claim on a wiki page cites its copy via `[[raw/...]]`. A page whose
   source was never copied cannot be verified and cannot be recompiled.

## Reading documents

Office and PDF documents (docx, pptx, xlsx, odt, rtf, epub, pdf — contracts,
quotes, invoices) need a text extractor before they can be read. **Optional
external tool:** a CLI such as `anydoc <file>` that prints Markdown to stdout
works well here; install one and note its name in this section. Common caveat —
**no OCR, silent failure**: image-only slides and scanned PDFs come back
near-empty with a success exit code, so if the output looks implausibly small
for the file, read the file directly as images instead.

## What lives where
Directory schema is in `kb/AGENTS.md` §2 — read it there rather than duplicating it here (a copy in this file goes stale fast).
