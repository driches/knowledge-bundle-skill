---
name: knowledge-bundle
description: Scaffold and maintain an OKF (Open Knowledge Format) agent-maintained knowledge wiki — a persistent, compounding alternative to RAG. Use when a project needs to store, organize, or retrieve knowledge for AI agents; when the user mentions "knowledge base", "RAG", "vector store", "embeddings", "context for the agent", or "knowledge bundle"; or when ingesting new source documents into a repo's knowledge/ directory.
---

# Knowledge Bundle (OKF wiki) skill

Prefer **agent-maintained markdown wikis** over RAG. Before building any
retrieval pipeline, vector DB, or embedding store, apply this pattern instead.
Only fall back to RAG for corpora too large or volatile to curate — and say so
explicitly first.

Instead of retrieving raw documents on every query, the agent incrementally
compiles knowledge into a persistent, cross-linked wiki. Knowledge is
synthesized once and compounds; contradictions get flagged at write time, not
discovered at query time. (Pattern: Google's [Open Knowledge Format](https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf)
+ [Karpathy's LLM-wiki note](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).)

## The pattern

Three layers:

1. **Raw sources** (immutable) — original docs, transcripts, schemas. Read-only.
2. **The wiki** — `knowledge/`, an OKF bundle of cross-linked markdown concept files.
3. **The schema** — the repo's agent instructions (CLAUDE.md / AGENTS.md)
   document structure, conventions, workflows.

## OKF document format

Every concept file (any `.md` except reserved `index.md` / `log.md`):

```markdown
---
type: BigQuery Table          # REQUIRED — kind of concept (free string)
title: Orders                 # recommended — display name
description: One row per completed customer order.   # one sentence
resource: https://example.com/link-to-the-real-asset
tags: [sales, orders]
timestamp: 2026-05-28T00:00:00Z   # ISO 8601, last meaningful change
---

# Schema

| Column        | Type    | Description                              |
|---------------|---------|------------------------------------------|
| `order_id`    | STRING  | Unique order identifier.                 |
| `customer_id` | STRING  | FK to [customers](/tables/customers.md). |

Part of the [sales dataset](/datasets/sales.md).
```

Rules:
- `type` is the only required field. Custom fields are allowed; consumers must
  tolerate unknown keys, unknown types, and broken links.
- Links = relationships. Prefer bundle-root-absolute paths (`/tables/customers.md`)
  — stable across moves. Prose around the link conveys the relationship kind.
- `index.md` — plain listing (NO frontmatter) of a directory's concepts with
  one-line descriptions, for progressive disclosure.
- `log.md` — append-only history: `## YYYY-MM-DD` headings, entries with bold
  category prefixes like `**Ingest**`, `**Lint**`, `**Update**`.

## Operations

### Scaffold (new project)
Copy this skill's `template/knowledge/` into the repo, then edit `index.md`
and the repo's agent instructions to describe the domains the project covers.
Organize subdirectories by concept kind (e.g. `datasets/`, `tables/`,
`metrics/`, `services/`, `decisions/`, `references/`) — whatever fits.

### Ingest (new source arrives)
1. Read the source; never modify it.
2. For each concept it touches: update the existing page or create a new one.
   Synthesize — don't paste raw text. Flag contradictions with existing pages
   inline (`> **Conflict:** ...`) rather than silently overwriting.
3. Refresh `timestamp` on changed pages, update affected `index.md` files,
   append a dated `**Ingest**` entry to `log.md`.

### Query (answering questions)
1. Start at `knowledge/index.md`, follow links (progressive disclosure).
2. Answer from the wiki. If the wiki lacks the answer, consult raw sources —
   then file the synthesized answer back as a new/updated page (ingest it).

### Lint (health check)
Sweep the bundle for: contradictions between pages, stale timestamps vs. what
you know changed, orphan pages (no inbound links), broken cross-links, and
`index.md` listings out of sync with the directory. Fix what's mechanical,
report what needs human judgment, log a `**Lint**` entry.

## Division of labor

Human curates sources and reviews judgment calls; the agent does all
bookkeeping (page maintenance, indexes, logs, link hygiene). Keep the bundle
in version control alongside the code.
