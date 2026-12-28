# Roadmap & Architecture Handoff — Discovery session 10

Status: IN DISCOVERY, Q-185–Q-189 OPEN, 2026-12-28. Sessions 01–09 approved incl. Q-174 scope/priorities and Q-184 acceptance/risk planning. This is the final Discovery session, not a final architecture, stack, detailed database design, implementation, testing, actual integration, repository visibility change or expenditure authorization.

## Inputs and guardrails (approved)
Read [vision](PRODUCT_VISION.md), [34 consolidated requirements](REQUIREMENTS.md), [18 decision cards](DECISION_REGISTER.md), [MVP scope](MVP_SCOPE.md), [priorities](MVP_PRIORITY_MATRIX.md), [traceability](TRACEABILITY_MATRIX.md), [security/NFR](SECURITY_RELIABILITY_NFR.md), [feasibility](FEASIBILITY_REPORT.md), [29-entry integration registry](INTEGRATION_REGISTRY.md), [22 scenario Technical Validation Plan](TECHNICAL_VALIDATION_PLAN.md), [MVP Acceptance Plan](MVP_ACCEPTANCE_PLAN.md) and [18-risk register](RISK_REGISTER.md). The historic 165 R IDs and component-level priorities are retained. All TV scenarios NOT TESTED, AC families NOT RUN, risk estimates unmeasured.

- Single owner with 2FA and private data/communication encryption for all configurations; no PII/real CVs/employment details or secrets in public repo. Synthetic first; real-data controlled private tests only on separate authorization.
- Meaningful lawful aggregate automated coverage is essential; baseline first, PO sets threshold/viability before dependent implementation. No named portal or Free model path guaranteed; deterministic extraction, no model fallback.
- Both sanctioned SIWC and API if independently validated; compare Free/Plus/API and one alternative, task-specific qualitative suitability, no global numerical AI KPI or application time reduction KPI. Cheapest adequate authorized task route, no automatic paid fallback. PLN 50 monthly AI cap, 80% warning, forecasts and separate paid consent; 30 active-day operational experiment later.
- RPO <=5m/RTO <=1h, routine encrypted backup retention 30 days, p95 <=1s ordinary core, WCAG 2.2 AA objective; feasibility and release evidence required. No fixed uptime percentage. All applicable Must and critical safety gates pass; optional connections disabled if ineligible; nonblocking defects require PO documented acceptance.

## Draft stage overview (refines approved ordering; no durations or final stack)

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

## Architecture comparison — open preferences, not scores/results

Hard filters: permitted provider/deployment/access, privacy/encryption/2FA, capability compatibility and recovery feasibility, lawful automated coverage, at least one sanctioned viable AI path and budget safety. Eliminate or isolate non-eligible options, escalate essential failures. Compare feasible local-private, personally hosted/private-cloud and justified hybrid options on cost/TCO, practical desktop/mobile access, maintenance, portability, operational resilience, task suitability and skill fit. Record versioned evidence/limitations and alternatives; no invented eligibility/cost. Proposed ADR includes context, criteria, evidence, candidates, decision, consequences/risk, fallback and PO approval; no final framework/schema/API/provider selection today.

## First-round questions (OPEN)

| ID | Topic | Recommendation (proposal) |
|---|---|---|
| Q-185 | Architecture trade-off | Minimum total cost/maintenance with practical access and portability among all eligible options; compare local vs cloud fairly |
| Q-186 | Technology preference | Prefer familiar technology if adequate (e.g. TS/React frontend only if appropriate), no binding stack |
| Q-187 | Delivery workflow | Plan per stage; small tested PRs, documented evidence, merge only with later authority; stage sign-off before next |
| Q-188 | Validation spend | Proposed one-off PLN 10 for necessary API test within existing monthly PLN 50 if same month, separate actual consent; free/synthetic first |
| Q-189 | Repository/runtime | Public code/docs/synthetic fixtures only, private authorized runtime/storage; no repository settings changed |

Next: record responses, prepare final roadmap, architecture decision packet template, Technical Validation handoff, Discovery exit checklist and explicit session 10/final Discovery approval. Actual Technical Validation is separate — obtain authorized scope/data/accounts/spend before any execution, no real applications/sends during validation. No duplicate requirement groups or material change without PO.
