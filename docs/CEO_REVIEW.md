# CEO Review — Joistbook

## Premise challenge
The pain is real, but “AI code assistant” is too broad. The business only works if the wedge is jurisdiction-specific and citation-first. Inspectors will not pay for clever prose; they will pay for defensible answers they can put in a report.

## ICP decision
Narrow to solo residential inspectors and small firms in amendment-heavy markets. Municipal inspectors and commercial plan reviewers have different workflows and procurement friction; defer them.

## Wedge decision
Ship one jurisdiction cluster and top 50 recurring residential structural/stair/egress questions. Do not claim broad code coverage until the corpus and editorial process prove reliable.

## GTM critique
SEO volume is attractive but slow and broad. The faster route is CE/certification, inspector communities, and conference demos where code questions already signal pain. The free demo should not be generic; it should ask for the inspector’s jurisdiction and show override awareness.

## Economics critique
$49/month solo is plausible only if the product saves time weekly and reduces anxiety. $199/month firm plan needs admin, shared notes, onboarding value, and report-export hooks. Editorial costs could eat margins if expansion is undisciplined.

## Moat critique
The moat is not AI. The moat is a maintained local amendment graph, answer acceptance telemetry, and trust from citation discipline. Build that from day one.

## Architecture critique
RAG must be constrained. Every answer needs corpus version, citations, and amendment hierarchy validation. The app should prefer no-answer over hallucination.

## Observability critique
Track not just usage but trust: accepted answers, citation opens, saved-to-report, corrections, “called senior inspector anyway,” and no-answer events.

## Failure modes
- Generic chatbot positioning invites distrust.
- Wrong citation creates reputational damage.
- Too many jurisdictions before editorial operations are ready.
- Licensed code constraints slow corpus ingestion.

## Improvements made after review
- PRD narrowed to one jurisdiction cluster and top-50 questions.
- Architecture added citation validation, corpus versioning, and no-answer state.
- GTM shifted from broad SEO to CE/community/conference wedge.
- Risk plan foregrounded content rights and liability.
