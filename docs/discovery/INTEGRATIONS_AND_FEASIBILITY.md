# Integrations & Feasibility
Status: PROPOSED
Session 06. Evaluate source access, restrictions, communication integrations, document formats and permissions (Q-094–Q-098). Carry Q-077 and Q-081: compare commercial API, local models, self-hosting, BYOK and hybrid execution on cost, licensing, quality and operational feasibility. Billing selection deferred (Q-079). No provider, final architecture or implementation approved. Validate access and terms before claiming feasibility; manual fallback remains available. No personal data in public repository.

## Accepted integration direction
- Support Polish and international job sources with configurable target markets.
- Use permitted automated access methods and manual import fallback; minimize unnecessary token consumption, including for sources without APIs.
- Read recruitment messages, propose status updates, prepare replies and send only with explicit authorization.
- Support PDF, DOCX, Markdown, plain text, image import and structured data exchange formats; detailed import/export matrix remains open.
- Provide central integration management with permission scope, connection status, testing and disconnection.
Proposed token-efficient ingestion: permitted retrieval, deterministic extraction, deduplication/change detection, deterministic filtering, targeted semantic analysis, persistence. This is a conceptual proposal, not approved implementation. No source access or provider terms verified yet. Next: Q-099–Q-103. Economic feasibility remains open.

## Accepted source efficiency and feasibility gates
- Do not use AI for job-source extraction, including fallback; report parser failure.
- Reuse analysis results and reanalyze only after material changes to listing, career knowledge or matching criteria.
- Use bounded permitted recovery attempts, expose integration status and propose alternatives.
- Provide internal calendar and optional external calendar integrations; external event creation requires approval.
- Before MVP inclusion, verify integration access, terms, costs, data quality, stability, limits and alternatives.
Q-099 applies to job-source extraction, not semantic analysis or unrelated document import. Next: Q-104–Q-108 economic feasibility assumptions. No actual provider prices, terms or integration access verified yet. Billing remains deferred.
