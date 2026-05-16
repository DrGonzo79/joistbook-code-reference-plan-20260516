# Architecture — Joistbook

## System overview
Joistbook is a citation-first RAG product with an offline-capable mobile shell.

## Components
- Mobile web app/PWA: low-light mode, large touch targets, offline cache, saved job notes.
- API: auth, jurisdiction selection, query orchestration, answer generation, telemetry.
- Retrieval service: hybrid semantic + lexical search over code sections, amendments, FAQs, and editorial notes.
- Code corpus pipeline: ingest public IRC materials where legally allowed, licensed code content where required, state/county/city amendments, effective dates, and override rules.
- Editorial console: verify amendments, resolve conflicts, publish corpus versions.
- Observability: answer latency, citation coverage, no-answer rate, conflict events, user feedback.

## Data model
- Jurisdiction(id, name, type, parent_id, effective_date_rules)
- CodeSection(id, code_family, version, section_number, title, body, source_url/license)
- Amendment(id, jurisdiction_id, code_section_id, effective_start, effective_end, override_type, body, source)
- CorpusVersion(id, jurisdiction_cluster, published_at, editor_id, changelog)
- Query(id, user_id, job_id, text, jurisdiction_id, corpus_version_id, answer_id)
- Answer(id, verdict, summary, citations[], local_override, confidence, safety_flags)
- SavedNote(id, job_id, answer_id, report_text)

## AI/model strategy
- Retrieval-first, generation-second. The model may summarize and compose field guidance, but it cannot invent sections.
- Use embeddings for semantic lookup plus BM25 for exact code terms.
- Use deterministic citation validation before answer display.
- Use small/fast models for query rewriting and answer formatting; reserve larger models for conflict explanation and editor workflows.
- Generate “I don’t know / verify manually” when citations are missing or amendments conflict.

## Security and compliance
- No legal-advice claims.
- Versioned audit log for every answer.
- Firm-level user management and export controls.
- Licensed content tracking; do not scrape or redistribute restricted code material without rights.

## Integration roadmap
- Report-writing exports.
- CRM/job management links.
- CE course partner portals.
- Multi-code modules: electrical, mechanical, plumbing.
