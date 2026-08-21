# Open Classical Text Worker

**A serverless RAG backend that turns a Custom GPT into a philosophy research assistant, engineered around free-tier infrastructure constraints.**

This public repository is the project's **documentation and demo showcase**. The production implementation, deployment configuration, administration proxy, and operational tooling are maintained in a private repository.

**[Try the live demo](https://chunking.aminbm1919.workers.dev/demo)** — search the corpus and compare lexical, semantic, and hybrid (RRF) retrieval.

**[Read the case study](docs/CASE_STUDY.md)** — *Engineering a Production RAG Backend on $0/month*.

## What the system does

The worker discovers, caches, indexes, and retrieves primary-source texts from scholarly archives including Marxists Internet Archive, Project Gutenberg, Wikisource, JSTOR, CORE, and arXiv. It serves research workflows to a Custom GPT through OpenAPI actions and maintains project memory with evidence-aware retrieval.

Two invariants shape the design:

- **Candidates are not evidence.** Discovery and search produce candidates; only reading or parsing a source produces citable evidence.
- **Memory is context only.** Stored project memory never substitutes for reading the underlying sources.

## Architecture at a glance

![Architecture diagram](docs/assets/architecture.svg)

The system combines:

- a Cloudflare Worker entry point for research and guarded administration flows;
- central and sharded D1 databases for registry, sessions, scoring, text metadata, and FTS5 retrieval;
- R2 for full-text bodies;
- Neon pgvector for corpus embeddings;
- Qdrant for project-memory vectors;
- scheduled, lock-aware maintenance jobs for ingestion, pruning, and vector lifecycle work.

The core research flow is:

```text
discover -> parse -> search inside selected text -> read -> score evidence -> promote
```

## Retrieval design

Search inside a resolved text uses two branches and fuses their ranks:

- **Lexical retrieval:** SQLite FTS5 with field-aware scoring and phrase/title signals.
- **Dense retrieval:** nearest-neighbor search over topic-routed embeddings.
- **Fusion:** weighted Reciprocal Rank Fusion with cross-branch deduplication; curated value scores are tie-breakers, not relevance substitutes.

The storage design also includes document-level SimHash deduplication, tombstoned vector deletes, evidence-quality gates, SSRF defenses, bounded background work, and aggressive caching to stay within serverless limits.

## Public documentation

The `docs/` directory contains the public engineering record:

- [Architecture](docs/architecture.md)
- [Technical specification](docs/technical_specification.md)
- [Data-flow diagrams](docs/dfd.md)
- [Machine-oriented system map](docs/machines.md)
- [Route inventory](docs/ROUTES.md)
- [Runtime flags](docs/FLAGS.md)
- [Wire contract](docs/WIRE_CONTRACT.md)
- [Deployment changelog](docs/CHANGELOG.md)
- [Design studies](docs/design/)

Most detailed engineering documents are written in Persian (Farsi). Public diagrams and documentation may describe implementation behavior, but the production source code and deployment assets are not distributed from this repository.

## Related project

[md for AI](https://github.com/aminbm1919/md-for-AI) converts books (`.docx`, `.epub`, `.pdf`, and `.html`) into tagged, chunked Markdown suitable for retrieval workflows.

## License

The material published in this documentation repository is available under the [MIT License](LICENSE).
