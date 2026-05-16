# PRD — Joistbook

## Problem
Residential inspectors need fast, jurisdiction-aware, citation-backed building-code answers in the field. The status quo is fragmented across IRC books, amendment PDFs, memory, peer calls, and static search.

## ICP
- Solo residential inspectors doing 30+ inspections/week.
- Small inspection firms onboarding new inspectors.
- Jurisdictions where state/county/city amendments materially override baseline IRC.

## Jobs To Be Done
1. When I see a questionable condition onsite, tell me the applicable rule and local exception before I leave.
2. When I write a report, give me the exact citation and plain-English defect language.
3. When a new inspector joins, reduce dependence on senior memory and binders.

## MVP Scope
- Mobile-first web app with offline cache for one jurisdiction cluster.
- Natural-language code Q&A.
- Answer cards containing verdict, IRC citation, local amendment, practical takeaway, confidence, and “open source” citation view.
- Top 50 recurring residential structural/stair/egress questions.
- Admin/editor tool to load amendments, effective dates, and override priority.

## Non-goals
- Not legal advice.
- Not all trades/codes on day one.
- Not report-writing automation until citation trust is proven.

## Core user flow
1. Inspector selects jurisdiction or GPS-suggested city/county.
2. Asks: “max riser height for residential stairs?”
3. Joistbook retrieves baseline IRC section + local amendments.
4. App returns pass/fail guidance, citation, override note, and report-ready wording.
5. Inspector saves answer to job notes.

## Requirements
- P95 answer time under 5 seconds online; offline fallback under 1 second for cached top questions.
- 100% of generated answers must show at least one source citation.
- No answer above “medium confidence” unless source and amendment hierarchy agree.
- Editorial review queue for new or conflicting jurisdiction material.
- Audit trail for corpus version used in each answer.

## Success metrics
- 10 pilot inspectors onboarded.
- 70%+ accepted answer rate for top 50 questions.
- 50%+ pilot-to-paid conversion at $49/month.
- Median field lookup time under 20 seconds.
