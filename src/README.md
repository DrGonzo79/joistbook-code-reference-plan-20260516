# Source Placeholder

This repository is a build-plan/prototype repo. Production implementation should start with:

- `/apps/web` PWA for inspector field UI
- `/apps/api` for query orchestration and telemetry
- `/packages/corpus` for code/amendment ingestion
- `/packages/retrieval` for hybrid search and citation validation
- `/packages/editorial` for amendment review workflows

Suggested stack: TypeScript, Next.js or Remix PWA, Postgres + pgvector, OpenSearch/BM25, object storage for source docs, and a model gateway with strict citation validation.
