# Roadmap & Architecture Handoff — Discovery session 10

Status: ACCEPTED — Q-190/D-197, 2026-12-28. Q-185–Q-190 accepted; sessions 01–10 approved, Discovery closed. Explicit hold: Technical Validation NOT STARTED, PO will initiate it in a new chat. This is the final Discovery roadmap, not a final architecture, stack, detailed database design, implementation, testing, actual integration, repository visibility change or expenditure authorization.

## Inputs and guardrails (approved)
Read [vision](PRODUCT_VISION.md), [34 consolidated requirements](REQUIREMENTS.md), [18 decision cards](DECISION_REGISTER.md), [MVP scope](MVP_SCOPE.md), [priorities](MVP_PRIORITY_MATRIX.md), [traceability](TRACEABILITY_MATRIX.md), [security/NFR](SECURITY_RELIABILITY_NFR.md), [feasibility](FEASIBILITY_REPORT.md), [29-entry integration registry](INTEGRATION_REGISTRY.md), [22 scenario Technical Validation Plan](TECHNICAL_VALIDATION_PLAN.md), [MVP Acceptance Plan](MVP_ACCEPTANCE_PLAN.md) and [18-risk register](RISK_REGISTER.md). The historic 165 R IDs and component-level priorities are retained. All TV scenarios NOT TESTED, AC families NOT RUN, risk estimates unmeasured.

- Single owner with 2FA and private data/communication encryption for all configurations; no PII/real CVs/employment details or secrets in public repo. Synthetic first; real-data controlled private tests only on separate authorization.
- Meaningful lawful aggregate automated coverage is essential; baseline first, PO sets threshold/viability before dependent implementation. No named portal or Free model path guaranteed; deterministic extraction, no model fallback.
- Both sanctioned SIWC and API if independently validated; compare Free/Plus/API and one alternative, task-specific qualitative suitability, no global numerical AI KPI or application time reduction KPI. Cheapest adequate authorized task route, no automatic paid fallback. PLN 50 monthly AI cap, 80% warning, forecasts and separate paid consent; 30 active-day operational experiment later.
- RPO <=5m/RTO <=1h, routine encrypted backup retention 30 days, p95 <=1s ordinary core, WCAG 2.2 AA objective; feasibility and release evidence required. No fixed uptime percentage. All applicable Must and critical safety gates pass; optional connections disabled if ineligible; nonblocking defects require PO documented acceptance.

## Roadmap overview (approved handoff; no durations or final stack)

| Stage | Goal and deliverable | Gate / dependencies |
|---|---|---|
| 0 Discovery | Complete and approve session 10, coherent documentation baseline and handoff | Explicit PO approval; remaining evidence gates assigned, not faked as resolved |
| 1 Technical Validation | Execute separately approved reproducible TV scenarios on synthetic data first, necessary authorized controlled reference evidence. Integration registry results, permitted coverage baseline, AI eligibility/alternative task benchmark, cost/TCO, privacy and local/cloud/recovery feasibility, decision packet. | G1 from acceptance plan; actual scope/access/spend separately authorized. Essential failure or insufficient evidence => PO decision, no dependent implementation |
| 2 Architecture Decision & Delivery Plan | Compare eligible deployment and stack alternatives against hard gates and decision rubric; propose modular boundaries/data/security/operations plan, ADRs, cost forecast and delivery/PR breakdown. | Evidence from TV and explicit PO architecture/implementation plan approval. No architecture chosen during Discovery |
| 3 Foundation | Owner authentication and 2FA, private data/backup posture, Career Memory, portable data, approval/audit, task/provider/permission/budget foundation and synthetic manual pilot. | CR-01–05, 17–32 applicable foundations; tested scoped slice; manual-only pilot not complete MVP |
| 4 Job Radar | Validated automated source discovery, deterministic parsing, mission criteria, dedup/freshness/fit, daily digest and unknown section, review/relevance. | CR-05–10/33; threshold approved after baseline before dependent work; meaningful coverage demonstrated for completed MVP |
| 5 Application workflow | CV Lab, evidence-safe edit/preview/export, copyable form answers/manual/authorized handoff, recruitment tracking/calendar/reminders, contextual AI and task/approval continuity. | CR-02/11–13/15/17–21; end-to-end synthetic value slice |
| 6 Depth and integration | Approved detailed settings, analytics, alerts/digest, conditional validated mail/calendar/owner channels and dual eligible AI routes, optional alternative if feasible. | CR-14–16/21–24/33; mandatory controls apply to activated optional connections; CR-34 non-goals unchanged |
| 7 MVP acceptance and release | AC-01–34 automated applicable Must checks, joint synthetic walkthrough, separately permitted private controlled checks, performance/accessibility/security/restore/rollback evidence; PO release approval. | G2; no known applicable mandatory failures or critical/high impact core/security/privacy/data defects; nonblocking documented/PO accepted |
| 8 Operational evaluation | 30 active days, weekly cost check, intentional API cost experiment under separate paid consent/budget, outcomes and qualitative tuning. | G3; after release, not extra fixed pre-release trial; future commercial decision deferred |

Stages are planning slices, may have multiple logical PRs; exact task breakdown, time/cost estimates, environments and technology selection follow evidence and PO approval. Cross-cutting CR-19/25–32/34 are not deferred to last stage; implement mandatory controls when affected capability introduced.

## Architecture comparison — accepted preference rubric, not scores/results

Hard filters: permitted provider/deployment/access, privacy/encryption/2FA, capability compatibility and recovery feasibility, lawful automated coverage, at least one sanctioned viable AI path and budget safety. Eliminate or isolate non-eligible options, escalate essential failures. Compare feasible local-private, personally hosted/private-cloud and justified hybrid options on cost/TCO, practical desktop/mobile access, maintenance, portability, operational resilience, task suitability and skill fit. Record versioned evidence/limitations and alternatives; no invented eligibility/cost. Proposed ADR includes context, criteria, evidence, candidates, decision, consequences/risk, fallback and PO approval; no final framework/schema/API/provider selection today.

## Accepted decisions (Q-185–Q-189)

| ID | Topic | Accepted direction |
|---|---|---|
| Q-185 | Architecture trade-off | Low full TCO, simple maintenance, convenient access and portability after all hard eligibility gates; compare local/private cloud/hybrid fairly |
| Q-186 | Technology preference | Prefer technology already familiar to PO if adequate; no binding stack or assumed exact experience |
| Q-187 | Delivery workflow | Plan per stage; small tested PRs, documented evidence, merge only with later authority; stage sign-off before next |
| Q-188 | Validation spend | Planned total PLN 10 AI API validation cap inside monthly PLN 50; separate actual consent, free/synthetic first; no additional test budget or automatic reset. |
| Q-189 | Repository/runtime | Public code/docs/synthetic fixtures only, private authorized runtime/storage; no repository settings changed |

Q-190 final session and Discovery approval ACCEPTED; do not start Technical Validation in this chat. Await PO initiation in a new chat. See [Technical Validation Handoff](TECHNICAL_VALIDATION_HANDOFF.md) and [Discovery Exit Report](DISCOVERY_EXIT_REPORT.md). Actual Technical Validation is separate — obtain authorized scope/data/accounts/spend before any execution, no real applications/sends during validation. No duplicate requirement groups or material change without PO.

## Stage approval and proposed PR slices

These are logical delivery packages for planning, not authorized branches, exact task specifications or estimates. Stage 1 experiments are isolated validation, not product delivery; public artifact PRs include only synthetic reproducible harnesses if permitted and sanitized evidence. Guardrails apply from first dependent slice, not only stage 7. A PR does not count as complete simply because code merged; applicable tests and acceptance evidence required. Actual PR merge/deploy authority is determined in each expressly approved stage plan.

| Stage | Candidate PR or deliverable groups | Required stage exit evidence |
|---|---|---|
| 0 | Discovery docs + Q-190 baseline | Explicit approval; all planning decisions resolved or assigned to evidence/future gate; immutable history |
| 1 | TV-V1 permission evaluation and source viability; TV-V2 synthetic data and recovery; V3 AI/economics and topologies; V4 handoff/optional adapters; V5 integrated coverage evidence and disposition | All TV scenarios classified with actual evidence or permitted skip reason; essential rights, coverage threshold/viability, at least one sanctioned AI route and recovery feasibility resolved; test spend reconciled; PO decides failed/conditional essential gates. See handoff. |
| 2 | ADR packet and architecture/security/data boundary proposals; cost estimate and technology/dependency selection; build-stage PR plan | Evidence-based selected architecture with alternatives, threat/recovery and cost plan; explicit approval of architecture and first build stage before implementation |
| 3 | Owner auth/security; knowledge/provenance and data lifecycle; task/audit/consent and provider-budget foundation; synthetic manual workflow | Single owner mandatory 2FA, private encrypted storage, truth/approval/backup/runtime boundaries; relevant AC-01–05/17–32 pass; synthetic manual pilot not complete MVP |
| 4 | Mission criteria and scheduling; permitted adapters/deterministic extraction and cache; integrity/freshness/fit; review/digest | Approved aggregate automated coverage and relevance gate, 24h maximum verified status, explicit unknown section; representative AC-05–10 and notification controls |
| 5 | Editing/templates/export and evidence; manual/eligible application handoff, immutable snapshot; status/timeline/calendar; contextual orchestration | Synthetic full process passes applicable AC-02/11–13/15/17–21; no fabricated claims or unauthorized send/submission |
| 6 | Full agent controls/alerts; analytics; each independently eligible optional connector as separate small slice; two validated AI routes if feasible, alternative optional | Applicable Must/Must-C criteria and approved desired scope, isolated connector fallback and permission tests; no silent deferral; no-goals AC-34 respected |
| 7 | Automated regression and hard security/restore/performance/accessibility checks; manual E2E and controlled private checks; release defects and rollback | All applicable AC-01–34 evidence, no mandatory failures/critical-high impact core defects, documented and explicitly accepted nonblocking issues; explicit PO release approval |
| 8 | Weekly aggregate cost/outcome review and final 30 active-day evaluation summary | Approved cost constraints, measured subscription/API cash cost and full TCO, task qualitative feedback, outcome analysis and future decision; not precondition of release |

Each stage plan: scope and CR/AC/TV IDs, dependencies/evidence, proposed changes and non-goals, PR breakdown, applicable tests and results expected, cost/access/rollback and risk, stage exit criteria; PO approval before beginning. Each PR: summary, actual diff/changed files, validation results, security/privacy check, linked stage and requirement/evidence, known issues, no drift or unapproved data/external action. At stage conclusion verify merged state (if authorized), CI/tests, evidence, docs/STATE, remaining defects and risk; ask for explicit stage sign-off before next. No PR count/time estimates promised until evidence and technical plan available.

## ADR / architecture decision packet template (to complete after authorized validation)

1. Decision ID/date/version/status, scope, decision owner; context and linked CR/AC/TV/RK IDs.
2. Hard gate evidence matrix for each eligible deployment and stack candidate: permission/account tier, source coverage, AI route/quality-by-task, privacy/2FA/encryption, recovery (5m/1h) feasibility, cost guard, portability; PASS/FAIL/UNKNOWN with evidence links. Discard infeasible/unauthorized paths; unknown essential gate is not pass.
3. Feasible candidates: local-private, personally hosted/private cloud and justified hybrid; development/runtime access on desktop/mobile, hosting/data storage/backup costs (total and variable), maintenance/upgrade and security effort, portable export/provider swap, familiarity and learning/maintenance impact, performance/accessibility risks. Record measured values and evidence source/date, uncertainty and unavailable metrics. No arbitrary numerical weighting required: compare accepted criteria and explain trade-offs.
4. Proposed architecture: conceptual service boundaries and deployment/data access flows, auth/2FA and secret/data protection, permissions/queue/cost/cache/AI routing, deterministic ingestion, background tasks/notifications, observability/backup/restore/rollback, data portability, dependency/security review; select technologies only with evidence. Data model, exact APIs, UI and test/CI design after this gate, not in Discovery.
5. Decision: recommendation and rejected alternatives with reasons, residual risks, cost range assumptions, migration/fallback and exit criteria, implementation stage/PR breakdown. Explicit PO architecture/implementation approval after G1, or request revised evidence. Keep ADR in public repo without private URLs/credentials/personal data.

No final topology, technology choices, elapsed timeline, actual provider capability or cost result is claimed here.
