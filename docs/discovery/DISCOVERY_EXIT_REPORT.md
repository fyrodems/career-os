# Discovery Exit Report — Career OS

Date: 2026-12-28. Status: ACCEPTED — DISCOVERY COMPLETE (10/10), Q-190/D-197. PO explicitly approved final session and Discovery, and requested no start of Technical Validation in this chat. Technical Validation NOT STARTED; PO will initiate it in a new chat. This is the approved Discovery exit baseline, not a statement that Technical Validation, architecture, development, release or economic evaluation have passed.

## Discovery scope and outputs

Career OS is a privacy-aware single-owner job-search-first career management system with long-term retention of reusable facts and employment knowledge. First MVP covers complete assisted search, relevant lawful verified recommendations, truthful CV/form preparation, approved or manual handoff, tracked recruitment, internal scheduling, AI orchestration, analytic and cost feedback. Individual portals and optional mail/calendar/notification channels independently validated; meaningful automated coverage required; both SIWC/API if independently feasible with alternative benchmark; unauthorised actions forbidden. First-release exclusions preserved; long-term career management and commercial onboarding/billing deferred.

| Review item | Authoritative artifact | Exit status (planning only) |
|---|---|---|
| Vision/problems/goals/jobs-to-be-done | [Vision](PRODUCT_VISION.md) | APPROVED sessions 01/02; hiring outcome not guaranteed |
| Journeys and capability/business rules | [Journeys](USER_JOURNEYS.md), [Capabilities](PRODUCT_CAPABILITIES.md) | APPROVED sessions 02/03 |
| Knowledge/data, AI control/consent/automation | [Knowledge](KNOWLEDGE_AND_DATA.md), [AI](AI_AND_AUTOMATION.md) | APPROVED sessions 04/05; exact data model deferred |
| Integration feasibility and verification plan | [Feasibility](FEASIBILITY_REPORT.md), [Registry](INTEGRATION_REGISTRY.md), [TV plan](TECHNICAL_VALIDATION_PLAN.md) | APPROVED desk Discovery session 06; 29 registry entries, 22 scenarios NOT TESTED |
| Security, NFR and recovery | [Security/NFR](SECURITY_RELIABILITY_NFR.md) | APPROVED targets session 07; no actual security, recovery or availability results |
| Prioritized MVP/non-goals | [Requirements](REQUIREMENTS.md), [Scope](MVP_SCOPE.md), [MoSCoW](MVP_PRIORITY_MATRIX.md) | APPROVED session 08 Q-174; 34 CR groups, 165 original R IDs, no scope reduction |
| Quality criteria, risk and acceptance evidence | [Quality](QUALITY_ACCEPTANCE_RISKS.md), [Acceptance](MVP_ACCEPTANCE_PLAN.md), [Risks](RISK_REGISTER.md) | APPROVED session 09 Q-184; 34 AC families NOT RUN, 18 risks OPEN/unmeasured |
| Roadmap, architecture decision method and validation handoff | [Roadmap](ROADMAP_ARCHITECTURE_HANDOFF.md), [Handoff](TECHNICAL_VALIDATION_HANDOFF.md) | Q-185–Q-190 ACCEPTED; final stage/Discovery plan approved; no final stack or timeline |
| Decisions and traceability | [Decision register](DECISION_REGISTER.md), [History](DECISION_LOG.md), [Traceability](TRACEABILITY_MATRIX.md), [Questions](OPEN_QUESTIONS.md) | 18 decision areas, 197 historical D IDs including D-197 approved closure; 165 original R IDs and statuses preserved; no unresolved Discovery closure question. Technical Validation NOT STARTED. |

Source primary priority counts (unchanged approved baseline): 147 Must, 3 Must-C, 3 Should, 4 Should-C, 1 Could, 7 Won't; detailed mixed obligations preserved in historical priority snapshot. Counts not features, tickets or effort.

## Explicitly assigned remaining evidence gates

| Item | Why pending now | Owner & stage | Decision required |
|---|---|---|---|
| Allowed provider/source methods, permissions, limits, actual costs and model access | Desk findings do not establish technical entitlement; rules and pricing may change | Technical Validator, stage 1, separately authorized access only | Verify actual sanctioned routes, optional exclusions; at least one required viable AI path or PO decision |
| Aggregate job coverage threshold and viability | Q-175 explicitly baseline first; no fabricated percentage | Technical Validator and PO, V1/V5 G1 | Independently observed lawful active reference, measure scope/limits, PO sets threshold/viability before dependent build; manual only insufficient |
| AI suitability/model choice | Benchmark first; no aggregate numerical AI quality KPI | V3 validator/PO | Task-specific qualitative usefulness and mandatory correctness, cost, license/portability; both eligible SIWC/API if feasible, alternative benchmark |
| Private runtime/topology, exact architecture/stack/model/schema/configuration | Evidence not yet collected; avoid locking in unsupported design | Stage 1 comparison then stage 2 Architecture Decision; PO | Hard filters then low TCO, ease, useful access, portability, familiar tech when adequate; ADR/actual plan approval |
| Recovery/security, performance/accessibility feasibility and implementation acceptance | Accepted targets, not verified claims | G1 feasibility + G2 implemented tests | 5m RPO/1h RTO, p95 core ≤1s, WCAG 2.2 AA objective; privacy/2FA/encryption, restore/rollback and mandatory gates |
| Actual validation account/data/spending authority | Planning cap is not access or payment consent | PO and Validator before relevant tests | Approve batch and scope, data/credentials/cost separately; planned total PLN 10 AI API inside monthly PLN 50, no paid dispatch without explicit consent |
| Detailed document formats, data semantics, recurrence/freshness/scheduling, test workloads and delivery estimates | User-level behavior/24h freshness already specified; detailed design, cadence of optional recurrence, supported parsing and practical environment follow evidence | Stage 1/2 and applicable build stage | Specify against approved scope/source criteria and privacy; Should deferral only PO, never silently drop Must or weaken accepted freshness |
| Release and defects | No product exists or evidence established by Discovery | G2 Stage 7 | All applicable mandatory criteria pass, joint synthetic E2E and authorized necessary private tests, explicit PO release/defect acceptance |
| Economics and future commercialization | Actual use required, customer billing deferred Q-079/Q-108 | G3 30 active days after release | Weekly costs and actual API/subscription/TCO comparison, no promise or commercial billing/credit decision |

Deferred questions Q-079 and Q-108 concern commercial billing/credit policies, not MVP blockers. Original proposed/open historical decisions remain preserved (including D-080 superseded for MVP by explicit later budget, D-004/D-005/D-010 as historical proposals), not hidden new closure blockers. No new changes to previously approved priorities, no release guarantee from risk planning, no claims of measured coverage, model entitlement, cost, availability or test pass.

## Exit checklist

- [x] Vision, problems, user needs and journeys approved.
- [x] Business rules, data/AI/human boundaries, consent and non-functional requirements documented.
- [x] MVP scope, priorities, explicit exclusions and consolidated traceability approved.
- [x] Desk research, integration registry, repeatable validation scenarios and known risks/constraints/dependencies recorded.
- [x] Quality criteria/measurement approach, acceptance plan and risk register approved, no unwanted time-reduction or general AI score KPI.
- [x] Stage workflow, architecture selection preferences, public/private boundary and planned validation cost cap accepted.
- [x] Remaining technical evidence gates assigned to separate authorized Technical Validation, architecture and release phases. No unresolved Discovery-blocking planning question.
- [x] Proposed roadmap, Technical Validation handoff and decision packet template prepared; docs tracked in GitHub as single source of truth.
- [x] Q-190 explicit PO approval of session 10 and Discovery exit; sign-off recorded in STATE, decision log/register and traceability (D-197). Explicit next-stage hold.

## What approval means

Q-190 approves the Discovery baseline and planned sequence, not selection of actual architectural technology, private account/data access, payment, executable tests, implementation, repository visibility changes or production release. Stage 1 separate test plan and explicit permissions follow. Technical Validation G1 results and specific coverage threshold must then be approved; Stage 2 architecture/delivery plan approved before first product implementation; G2 actual release approval and G3 evaluation independently apply. If essential evidence fails, stop and ask PO to choose a lawful viable alternative, revised scope or blocked path; no automatic bypass.

**Final disposition:** Q-190 ACCEPTED. Discovery closed 10/10 on 2026-12-28. Stop here. Technical Validation NOT STARTED, awaiting explicit initiation by PO in a new chat with separate test scope/account/data/spend permissions. No tests, data access, paid operations or product implementation performed.
