# knowledge-bundle-skill

A [Claude skill](https://docs.claude.com/en/docs/claude-code/skills) that makes
agents prefer **persistent, agent-maintained knowledge wikis** over RAG.

Built on two ideas:

- **[Open Knowledge Format (OKF)](https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf)** —
  Google's vendor-neutral spec: knowledge as plain markdown files with YAML
  frontmatter, one concept per file, `index.md` for progressive disclosure,
  `log.md` for history, markdown links as the relationship graph.
- **[Karpathy's LLM-wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)** —
  instead of retrieving raw documents on every query, the agent compiles
  knowledge once into a cross-linked wiki that compounds over time. The human
  curates sources; the agent does the bookkeeping.

## Why not RAG?

RAG re-derives understanding from raw chunks on every query. A knowledge
bundle synthesizes once: cross-references already exist, contradictions are
flagged at write time, and the whole thing is greppable, diffable,
version-controlled markdown that both humans and agents read natively. Reach
for embeddings only when the corpus is too large or volatile to curate — and
even then, treat the vector store as a cache over the curated bundle, not the
source of truth.

## Install

**Per-user** (all projects):

```bash
git clone https://github.com/driches/knowledge-bundle-skill ~/.claude/skills/knowledge-bundle
```

**Per-repo** (shared with your team): clone or vendor into
`.claude/skills/knowledge-bundle/` inside the repo.

Other agent frameworks can use `SKILL.md` as a plain instruction file — there
is nothing Claude-specific about the format.

## Use

- "Scaffold a knowledge bundle for this repo" — copies `template/knowledge/`
  and tailors it.
- "Ingest these meeting notes / this schema / this doc" — synthesizes into
  concept pages, updates the index, logs the change.
- Ask anything — the agent answers from the wiki first and files new answers
  back into it.
- "Lint the knowledge bundle" — contradiction/orphan/broken-link sweep.

## Layout

```
SKILL.md                 # the skill: conventions + ingest/query/lint workflows
template/knowledge/      # starter bundle to copy into a repo
  index.md
  log.md
  concepts/example-concept.md
```

## License

[MIT](LICENSE)
