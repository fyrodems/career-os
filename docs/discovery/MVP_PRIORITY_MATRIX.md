# MVP Priority Matrix — MoSCoW

Status: PROPOSED FOR PO APPROVAL (Q-174), 2026-12-28. This is a complete mapping of the 165 existing requirement records, including legacy IDs R-98 and R-99. Q-159–Q-173 scope choices are accepted; **the priority assignments below are proposed** until Q-174. Requirement statuses are preserved; broad historical PROPOSED records are not silently converted into accepted requirements, and explicitly DEFERRED records remain deferred. No actual integration validation, implementation, spending, final stack or architecture approval.

## Classification policy
- **Must (M)** — required for complete approved MVP or binding governance, safety, measurement and evaluation obligation. For NFR targets, demonstrate feasibility before implementation and acceptance before release; no claim of achieved results. An essential unmet gate requires PO decision, not a workaround.
- **Must-C (conditional Must)** — required once precise eligibility/applicability is established; do not enable if unvalidated. If an essential capability cannot be delivered through approved alternatives, stop and request PO decision. Conditional security obligations are mandatory when the corresponding optional feature is active.
- **Should** — valuable accepted desired capability or sensible product readiness recommendation; include where feasible, may be moved later only through explicit PO scope/trade-off decision. Not silently dropped.
- **Should-C** — desired optional provider integration after independent permitted validation and explicit connection/action consent; manual/non-connected workflow remains available. No account connection required for all users or named source guaranteed.
- **Could** — optional enhancement if feasible and resources allow; does not block MVP; keep accepted long-term direction. Independent alternative model production integration is Could within R-111/R-162; its benchmark is Must under R-117/R-121.
- **Won't** — expressly excluded first-release functionality. It is not a permanent ban on safe later product features, while no unauthorized submission/publication, secret disclosure, forbidden access or fabrication remain permanent rules. R-165 excludes features; enforcement mandatory.
- Mixed requirements have one **primary** priority for complete accounting and explicit component-specific classification in the notes. Optional user use does not mean a required safety mechanism is optional. Historical R-075 budget wording mapped to Must via R-101/R-104; no approval of customer billing, credit or superseded policy.

## Inventory and scope-level summary
| Primary class | Requirement records |
|---|---:|
| Must | 147 |
| Must-C | 3 |
| Should | 3 |
| Should-C | 4 |
| Could | 1 |
| Won't | 7 |
| Total | 165 |

Counts are requirement records, **not estimates, discrete features, tickets or percentages of development effort**; duplicates/refinements of the same capabilities intentionally retain stable IDs. Conditional/split priorities in row notes are not additional records. Most are Must because the PO selected a complete end-to-end workflow and strict security/data/quality controls; a lean release must implement these in cohesive slices instead of treating every record as an independent module. This scope is substantial for a single-user MVP. Estimate feasibility and sequencing only after validation; no timeline or capacity commitment yet.

## Capability/dependency overview (proposed sequencing, not final architecture)
| Package | Scope | Why | Dependencies / gates |
|---|---|---|---|
| P0 | Governance, scope and release viability | Mandatory lifecycle controls, single-user scope and coherent first value delivery; protect existing user constraints. | Scope approval and session 09 gates; P1–P11 where applicable. |
| P1 | Career Memory & evidence | Reusable verified information is the foundation of truthful matching and application output. | P0/P5/P8/P9; P2 and P3 consume approved facts. |
| P2 | Career Mission & Job Radar | Solve primary browsing, relevance and expired-listing problems; meaningful legal automatic coverage is essential. | P1/P5/P6/P7/P8; coverage gate R-152; feeds P3/P4/P11. |
| P3 | CV Lab & application handoff | Produce usable, truthful, reviewed documents; non-supported form workflow remains manual. | P1/P2/P5/P6/P8/P9; P4 preserves submitted version. |
| P4 | Application Manager & internal calendar | End-to-end tracking and follow-through even without mail or external calendar. | P2/P3/P5/P8/P9; optional P10 connectors enrich activity. |
| P5 | Orchestrator, agent settings & notifications | Coordinate context, consent, task control, transparent progress and safe automation without overriding user decisions. | P0/P1/P6/P7/P8/P9; serves P2–P4/P10/P11. |
| P6 | AI provider portability & economics | Support quality-constrained model choice and experiment with measured expenditure without silent billing. | P5/P7/P8; actual eligibility and cost/quality validation; operational 30-day pilot after release. |
| P7 | Integration management & validation | Evidence, permitted access, fallback and optional connections; source class gate independent of any named vendor. | P0/P8/P9 and Technical Validation Plan; all external routes conditional. |
| P8 | Security, privacy & incident control | Mandatory authentication, encryption, consent, scope, redaction and containment safety at every enabled boundary. | Cross-cutting across all packages; validate before real data; P9 recovery/operations. |
| P9 | Durability, availability, UX & release operations | Keep core usable, recoverable, responsive and accessible; enforce quality before release. | P0/P8 plus representative environments/benchmarks in session 09. |
| P10 | Conditional communications & external calendar | Optional independently validated enrichment, not prerequisites for manual application tracking. | P4/P5/P7/P8; TV-14–17, explicit send/write consent. |
| P11 | Career Analytics | Measure outcomes and cost using available trustworthy events; no unsupported causal claims. | P2/P3/P4/P6; sample and measurement definitions session 09. |
| P12 | Explicit non-goals and Interview Coach placeholder | Protect first release from unrelated feature expansion while retaining approved placeholder. | P0; no functional deferred modules; future reconsideration needs separate PO approval. |

### Suggested thin vertical delivery sequence (conditional on successful Technical Validation)
1. **Pre-implementation gate**: approved Discovery, current terms and eligibility for source/AI, lawful representative benchmark and coverage threshold, local/cloud comparison, recovery feasibility and estimated TCO. If insufficient authorized coverage or viable AI path, request PO decision before the dependent implementation. No named portal or Free inference guaranteed.
2. **Foundation and synthetic pilot**: P0/P7/P8/P9 baseline, owner authentication and protected storage, P1 confirmed facts/manual import, P5 task/consent/cost and P6 provider abstraction. Synthetic manual-only pilot validates data flow, not a completed MVP.
3. **Value workflow**: P2 permitted automated discovery with source provenance/availability/dedup/fit, P3 CV/material generation and review/manual handoff, P4 detailed statuses/internal calendar. P5 contextual assistant and task control connect them. Validate market coverage and no fabricated claims; maintain manual fallback.
4. **Depth, optional integrations and measurements**: complete daily digest, alerts and agent configuration, P11 analytics, P10 optional validated mail and external calendar/notification connectors, both sanctioned AI access paths if independently eligible, optional alternative after benchmark. Distinguish user optional activation from conditional feature availability.
5. **Release acceptance**: end-to-end synthetic and approved private controlled testing; security, data integrity, restore RPO/RTO, performance, responsive desktop/mobile, WCAG 2.2 AA target, no invalid action or spend, backup/rollback. No live implementation before authorization. 
6. **Operational MVP evaluation**: 30 active usage days and weekly economic review (R-116); measure actual incremental API costs deliberately if tested/approved, subscription use separately and full TCO, plus workflow metrics. This is after release, not a prerequisite requiring 30 days of use before release.

## Requirement-level matrix (stable IDs)

Each group has a common rationale/dependency from the overview. Individual overrides clarify scope, historical status, conditional applicability, or exclusions. Source of requirement text/status: [REQUIREMENTS.md](REQUIREMENTS.md). All priorities below remain proposed except historically preapproved hard constraints and explicit exclusions.

### P0 — Governance, scope and release viability

Mandatory lifecycle controls, single-user scope and coherent first value delivery; protect existing user constraints. Dependencies: Scope approval and session 09 gates; P1–P11 where applicable.

| Requirement | Existing status | Primary priority | Scope / rationale / applicability |
|---|---|---|---|
| R-001 — Repository is the authoritative project documentation; sessions are replaceable. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-002 — No personal data, actual CV, employment details or secrets in public repository. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-003 — No application submission without explicit user approval. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-004 — Never fabricate experience or skills. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-008 — Support AI portability, persistent state, modularity, auditability and reproducibility. | PROPOSED | Must | Core state, portability, audit/reproducibility supported by later accepted directions; broad modularity wording remains PROPOSED, no technical architecture selected. |
| R-009 — Minimize repetitive manual work while preserving human control. | PROPOSED | Must | Manual work reduction with mandatory human boundaries; broad original wording PROPOSED, later accepted workflow scope is binding. |
| R-011 — MVP serves one user. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-012 — Product behavior should be configurable rather than hardcoded to a particular person. | PROPOSED | Should | Future readiness/configuration rather than hardcoding one person. Personal identity/settings still configurable; no public registration or multi-user infrastructure in MVP. Original PROPOSED status retained. |
| R-014 — Target daily recommendation review of 5–10 minutes and weekly recruitment management of at most 30 minutes. | ACCEPTED | Must | Measure accepted review/management time targets; session 09 defines baseline and acceptance evidence. External hiring outcomes are not guarantees. |
| R-114 — Use synthetic data first; controlled real-data tests only in private environment. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-118 — Separate desk research in Discovery from authorized technical validation before implementation. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-119 — Record reproducible test scenario, expected and actual result, cost, performance, limitations and evidence. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-120 — Evaluate failed integration impact; seek PO decision to substitute, reduce scope or block implementation if essential. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-151 — Deliver complete assisted job-search workflow from career knowledge and opportunity discovery through truthful application materials, authorized submission or manual handoff and recruitment tracking. | ACCEPTED | Must | Complete core end-to-end value delivery, not manual-only prototype. |

### P1 — Career Memory & evidence

Reusable verified information is the foundation of truthful matching and application output. Dependencies: P0/P5/P8/P9; P2 and P3 consume approved facts.

| Requirement | Existing status | Primary priority | Scope / rationale / applicability |
|---|---|---|---|
| R-005 — Claims should reference verified evidence. | PROPOSED | Must | Core evidence requirement reinforced by R-027/R-055/R-153; original PROPOSED status retained until explicit reconciliation. |
| R-010 — MVP supports retention of career knowledge between active job searches. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-027 — Ask a short question about missing evidence and retain confirmed information for reuse; never fabricate claims. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-053 — Career Memory retains experience, education, skills, projects, responsibilities, achievements, certificates, evidence, goals, preferences, recruitment history, feedback and career decisions. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-054 — Support import of CVs, documents, professional profiles and other materials plus AI-assisted elicitation. | ACCEPTED | Must | Document/manual profile import and AI elicitation where permitted. Direct external profile connectors only if individually validated and PO-scope-approved; not obligatory. |
| R-055 — Distinguish user-confirmed, documented, inferred and outdated information; retain provenance. These attributes may overlap; detailed semantics remain open. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-056 — Automatically retain newly discovered information as unconfirmed; require approval before use in CVs. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-057 — Career Memory is the authoritative career knowledge source; master CV is a separate derived document. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-058 — Preserve conflicting career facts, flag conflicts and request user resolution. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-059 — Archive superseded information and retain change history. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-060 — Provide a Knowledge Inbox and approval directly within AI conversations. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-061 — Support complete export and import of knowledge, documents, settings, recruitment history and relationships. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-063 — Permit local and private cloud storage without vendor lock-in; public repository remains free of personal data. | ACCEPTED | Must | Compare local/private cloud and ensure portability/private storage. No requirement to deploy two production stacks. |
| R-064 — Support archival or permanent deletion with disclosure of affected relationships and consequences. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-066 — Retain source documents and provenance relationships while allowing user deletion of originals. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-153 — Include structured editable Career Memory, evidence/provenance, document import and AI-assisted information acquisition where permitted/validated, independent master CV and approval of new facts before CV use. | ACCEPTED | Must | Structured confirmed facts, evidence/import, AI assistance subject to authorized processing; no unverified CV claims. |

### P2 — Career Mission & Job Radar

Solve primary browsing, relevance and expired-listing problems; meaningful legal automatic coverage is essential. Dependencies: P1/P5/P6/P7/P8; coverage gate R-152; feeds P3/P4/P11.

| Requirement | Existing status | Primary priority | Scope / rationale / applicability |
|---|---|---|---|
| R-007 — Verify opportunity availability before recommending. | PROPOSED | Must | Availability verification reinforced by R-026/R-156; a source failure is not proof of expiry. Original status retained. |
| R-013 — Support hard constraints, soft preferences and flexible preferences in opportunity evaluation. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-015 — Support multiple search Career Missions with at most one active in MVP. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-016 — Hybrid scheduled and on-demand opportunity discovery, subject to feasibility. | ACCEPTED | Must | Scheduled and on-demand automated retrieval subject to authorized source gate; do not activate unvalidated sources. |
| R-017 — Central inbox, daily digest and optional high-fit alerts. | ACCEPTED | Must | Inbox and daily digest included; high-fit alerts optional for user, scope includes configurable in-app alerts; external channels Should-C. |
| R-020 — Reuse previous Career Mission settings with a brief freshness review. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-021 — Show opportunities with unknown mandatory criteria with a warning; unknown is not a confirmed mismatch. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-022 — Archive rejected opportunities and allow optional rejection reasons to improve recommendations. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-024 — Support Career Mission start, pause, resume and completion. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-025 — Merge duplicate listings into one opportunity, retain links to all source listings in opportunity details, and prefer the employer website. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-026 — Mark expired saved opportunities inactive, retain history and notify the user. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-028 — Stop new opportunity discovery when search is paused or completed while continuing to track ongoing recruitment processes. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-029 — Use Career Mission as the official term replacing Campaign. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-030 — Separate inbox, saved, rejected and active recruitment views. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-031 — Prefer employer source while displaying conflicting information and its sources. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-032 — Show previously encountered opportunities again; recurrence cadence remains open. | ACCEPTED | Should | Recurring presentation of already encountered opportunities is desired; material changes must still trigger correct re-analysis per R-094. Exact recurrence interval TBD; defer interval-based resurfacing only by PO-approved trade-off. |
| R-033 — Opportunity details include full listing information, sources, requirements and fit analysis. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-034 — Provide a percentage fit score, rationale, strengths and competency gaps; not a hiring probability. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-037 — Repeat recommendations after a defined interval or material listing change; interval TBD. | ACCEPTED | Should | Interval-based repeat recommendations desired; material-change detection and affected match reanalysis remain Must under R-094. Define recurrence cadence before release; any deferral requires PO decision. |
| R-038 — Support standard and user-defined Career Mission criteria. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-039 — Discover opportunities across job boards, LinkedIn, employer websites, specialist portals, public institutions and user-defined sources, subject to feasibility. | ACCEPTED | Must | Aggregate lawful market coverage required, individual named sources conditional, not all boards mandatory. |
| R-040 — Support manual opportunity import from URL, text, file or screenshot. | ACCEPTED | Must | URL/text/file/screenshot fallback, deterministic job-source extraction only, flag failure. |
| R-065 — Present potential fit separately without increasing confirmed Match Score. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-072 — Configurable discovery frequency per source plus on-demand discovery. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-088 — Support Polish and international job sources with configurable target markets. | ACCEPTED | Must | Configurable PL/international market scope; validate actual source coverage by selected market, no promise all markets covered at launch. |
| R-089 — Use permitted automated access methods and manual import fallback; minimize unnecessary token consumption, including for sources without APIs. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-093 — Do not use AI for job-source extraction, including fallback; report parser failure. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-094 — Reuse analysis results and reanalyze only after material changes to listing, career knowledge or matching criteria. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-105 — Prioritize Polish IT job boards, LinkedIn, employer websites and public institutions for feasibility research. | ACCEPTED | Must | Discovery/validation priority, not all named boards guaranteed; recheck source evidence before access. |
| R-109 — Prefer direct permitted portal integrations | ACCEPTED | Must | Direct permitted integration preferred; aggregation/manual fallback where rights/quality justify. |
| R-113 — Retain manual import and consider permitted alternatives including aggregators when direct integration fails. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-123 — Assess combined market coverage of all permitted opportunity sources rather than only individual integrations. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-152 — First MVP requires meaningful lawful validated automated market coverage; manual import remains fallback, not a substitute for this viability gate. | ACCEPTED | Must | Go/no-go gate: meaningful permitted automatic coverage validated against agreed sample; no individual named service required; manual fallback insufficient alone. |
| R-156 — Include full configured Career Mission/Job Radar discovery, verification, deduplication, fit, inbox, daily digest and optional high-fit alerts. | ACCEPTED | Must | Full Job Radar scope, daily digest and configurable high-fit alerts; individual source/notification connectors conditional. |

### P3 — CV Lab & application handoff

Produce usable, truthful, reviewed documents; non-supported form workflow remains manual. Dependencies: P1/P2/P5/P6/P8/P9; P4 preserves submitted version.

| Requirement | Existing status | Primary priority | Scope / rationale / applicability |
|---|---|---|---|
| R-006 — Preserve master CV during tailoring; version application documents separately. | PROPOSED | Must | Preserve master and immutable submitted copy (R-041/R-062/R-161); original wording PROPOSED; no multiple current working versions. |
| R-018 — Prepare application documents only after user expresses interest in MVP. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-023 — Separate document approval from explicit submission authorization. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-035 — Prepare tailored CVs, cover letters, recruiter messages and application form answers. | ACCEPTED | Must | CV/form answers Must; on-demand cover letters and recruiter replies Should (within accepted desired scope, defer only PO decision); no proactive follow-up; sending separately approved. |
| R-041 — Maintain one tailored CV per opportunity; preserve master CV independently. Editing and revision semantics remain open. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-052 — Allow manual and AI-directed edits to one current tailored CV per opportunity. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-062 — Retain an immutable copy of the actually submitted CV alongside one current working document. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-091 — Support PDF, DOCX, Markdown, plain text, image import and structured data exchange formats; detailed import/export matrix remains open. | ACCEPTED | Must | Accepted import/exchange formats (PDF, DOCX, Markdown, plain text, image import, structured data); PDF/DOCX output R-161. Detailed fidelity/direction matrix later. |
| R-107 — For unsupported submission integrations, prepare materials, redirect to form, provide copyable answers and allow user confirmation of submission. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-154 — Include tailored CV and copyable form answers plus optional on-demand cover letters and recruiter replies. | ACCEPTED | Must | CV/form answers Must, on-demand letters/replies Should within desired scope; manual handoff and explicit consent. |
| R-161 — Include editable document content, configurable templates, preview and PDF/DOCX export, independent master and immutable submitted snapshot. | ACCEPTED | Must | Content editor, configurable templates/preview, PDF/DOCX; no drag-and-drop layout editor requirement. |

### P4 — Application Manager & internal calendar

End-to-end tracking and follow-through even without mail or external calendar. Dependencies: P2/P3/P5/P8/P9; optional P10 connectors enrich activity.

| Requirement | Existing status | Primary priority | Scope / rationale / applicability |
|---|---|---|---|
| R-019 — Hybrid assisted and manual recruitment tracking, subject to integration feasibility. | ACCEPTED | Must | Manual tracking must work; integrated status proposals Should-C only once mailbox/other approved connector passes. |
| R-036 — Support detailed recruitment statuses: preparation, approval, submitted, screening, interviews, task, offer, rejection, withdrawal and hired. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-042 — Provide deadline reminders; automated follow-up drafting is not selected by Q-043. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-096 — Provide internal calendar and optional external calendar integrations; external event creation requires approval. | ACCEPTED | Must | Internal calendar/reminders Must; external Google/Outlook event integration Should-C; any write explicitly approved. |
| R-157 — Include detailed recruitment stages/status history, deadlines/reminders, immutable submitted CV and proposed status updates from validated integrations with manual fallback. | ACCEPTED | Must | Detailed timeline/snapshots/manual status/reminders; proposed updates from validated integrations Should-C. |
| R-159 — Include internal recruitment calendar/reminders; optional independently validated external integrations with event-write approval. | ACCEPTED | Must | Internal calendar and reminders Must; external calendar Should-C and event write authorization Must when enabled. |

### P5 — Orchestrator, agent settings & notifications

Coordinate context, consent, task control, transparent progress and safe automation without overriding user decisions. Dependencies: P0/P1/P6/P7/P8/P9; serves P2–P4/P10/P11.

| Requirement | Existing status | Primary priority | Scope / rationale / applicability |
|---|---|---|---|
| R-047 — Orchestrator: dashboard, state-aware conversational assistant and proactive suggestions for approval. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-067 — Adopt L1 autonomous discovery, availability checks, fit analysis, deduplication and reminders; L2 human approval of prepared documents, new confirmed facts and goal/preference changes; L3 explicit authorization for submission, recruiter contact and permanent deletion; L4 prohibit fabrication, unauthorized applications and publication of private data. Existing interest gate for document preparation remains binding. | ACCEPTED | Must | Autonomous L1 within allowed bounds; L2/L3 approval mandatory; L4 always prohibited. Scope cannot reduce these safety controls. |
| R-068 — Submission authorization applies only to the specific application and approved content; material changes require renewed authorization. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-070 — Use bounded recovery attempts and alternative methods within existing permissions; report unresolved problems and possible actions. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-071 — Expose activity history, statuses, errors, sources, costs, decision rationales and approvals. Cost availability and log retention remain open. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-073 — Orchestrator delegates tasks to specialized agents. | ACCEPTED | Must | Logical specialized task responsibility; no mandate for separate agents/services/complex orchestration stack. |
| R-074 — Persist progress and resume automatically when safe; otherwise request user decision. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-076 — Retrieve relevant knowledge and task state from persistent sources; pass only necessary context. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-077 — Minimize unnecessary AI calls; use deterministic mechanisms where appropriate. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-078 — Provide global and individual automation controls and configurable notifications. | ACCEPTED | Must | Automation and in-app notification controls; external channels conditional. |
| R-079 — Validate agent outputs with automated rules and additional AI review for high-risk tasks; existing human approvals remain mandatory. | ACCEPTED | Must | Automated rule validation and additional AI review on applicable high-risk tasks; never replaces approval. No paid task without consent. |
| R-080 — Propose persistent behavioral rules from user corrections; require user approval before applying them. | ACCEPTED | Could | Persistent rules suggested from corrections are approved product direction; propose optional first-MVP enhancement, distinct from Must configurable instructions/history/rollback (R-163). Deferral requires PO approval. |
| R-081 — Allow configurable agent instructions with change history and protection of higher-level safety rules. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-082 — Verify ambiguous external action outcomes before retrying; stop and request user decision if uncertainty persists. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-083 — Provide AI Task Center with task list, progress, queue, dependencies, errors, pause, cancellation and resume controls. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-084 — Support configurable authorization expiry and revocation before execution. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-085 — Orchestrator prioritizes tasks and accounts for dependencies; user can manually reorder tasks. | ACCEPTED | Must | Task dependencies/prioritization and manual reorder retained; no complex workflow engine mandated. |
| R-086 — Expose results, concise rationales, sources, assumptions and uncertainty. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-087 — Provide side-effect-free agent configuration testing, result comparison and rollback. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-155 — Include dashboard, contextual AI chat, AI Task Center, activity history and authorization management. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-163 — Include agent instruction/model/automation/budget settings, history, side-effect-free configuration testing, rollback and immutable security/authorization boundaries. | ACCEPTED | Must | Instructions/configuration/version history/safe tests and rollback; immutable safety rules. |
| R-164 — Provide in-app alerts/reminders/digests and optional validated external owner-notification channels with consent and privacy. | ACCEPTED | Must | In-app notifications Must, external channels Should-C if validated/consented. |

### P6 — AI provider portability & economics

Support quality-constrained model choice and experiment with measured expenditure without silent billing. Dependencies: P5/P7/P8; actual eligibility and cost/quality validation; operational 30-day pilot after release.

| Requirement | Existing status | Primary priority | Scope / rationale / applicability |
|---|---|---|---|
| R-069 — Support switching AI providers and selecting different models for different tasks without loss of knowledge or configuration. | ACCEPTED | Must | Portable task/model selection and context. Actual individual provider availability conditional. |
| R-075 — Monthly and task budgets, warnings and approval before exceeding budget selected provisionally; PO requests further cost and commercialization analysis due to recurring credit purchase friction. API economics and billing model remain open. | PROPOSED | Must | Historical provisional wording; resolved MVP budget direction covered by R-101/R-104/R-112. No standalone billing or customer credit feature; original PROPOSED status retained. |
| R-98 — Measure total cost including models, infrastructure, storage, maintenance, licensing and cost per active user. | ACCEPTED | Must | Full TCO and cost per active user measured; evaluation obligation, not promise of fixed infrastructure cost. |
| R-99 — Choose the least expensive model meeting task quality requirements. | ACCEPTED | Must | Cheapest sufficiently high-quality eligible model per task; quality threshold session 09. |
| R-100 — Keep non-AI functions available during AI unavailability; allow deferral or manual completion. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-101 — Set single-user MVP AI experiment monthly spending ceiling to PLN 50, excluding other infrastructure. | ACCEPTED | Must | PLN 50 monthly incremental AI cap, not all infrastructure or subscription expenses. |
| R-102 — Measure usage, cost, model, task type, duration, cache, retries and result quality; distinguish unavailable metrics from zero. | ACCEPTED | Must | Unknown telemetry explicitly unknown; usage/cost per provider and task; no assumption about SIWC available token details. |
| R-104 — Warn at 80% of AI budget; estimate costs before execution and block tasks predicted to exceed the limit; allow explicit manual budget increases. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-111 — Support non-AI operation and eventually alternative providers or local models if Free inference is unavailable. | ACCEPTED | Must | Non-AI operation Must; alternate independent model in production Could if adequate/feasible; alternative benchmark required R-117. |
| R-112 — On allowance exhaustion offer wait, manual completion or alternative model; paid execution requires prior approval. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-115 — Evaluate sanctioned Sign in with ChatGPT first; standard OpenAI API key also available for deliberate cost evaluation if independently validated, always with required paid approval (R-122). | ACCEPTED | Must | Evaluate SIWC first and independently validate metered API; no actual eligibility assumption; both routes if feasible R-122. |
| R-116 — Review single-user AI costs after 30 active usage days with weekly reviews. | ACCEPTED | Must | 30 active usage days and weekly cost review are mandatory post-release evaluation, not a pre-release wait requirement. |
| R-117 — Evaluate both local and cloud eligibility/cost before selecting architecture; validate ChatGPT Free, Plus, standard API and one alternative model. | ACCEPTED | Must | Local/cloud evaluation before architecture, Free, Plus, API and independent alternative tests mandatory as permitted (record ineligible); not production requirement for every path. |
| R-121 — Compare alternative model by low total cost, adequate task quality, favorable license and low vendor dependency. | ACCEPTED | Must | One alternative benchmark/license/cost/quality comparison required; production exposure Could if feasible. |
| R-122 — Provide both independently validated SIWC and standard API integrations if feasible; measure actual API usage/cost during the 30-active-day MVP experiment even when SIWC is available. | ACCEPTED | Must-C | Both SIWC and API in MVP if each is independently eligible, validated and approved; at least one viable sanctioned AI path for core scope, if not seek PO decision. Intentional API-cost experiment after release; no paid approval implied. |
| R-124 — Select task-appropriate AI model by adequate quality and cost; use deterministic extraction and appropriate filtering before semantic analysis. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-162 — Include both authorized SIWC and standard API if independently validated; test one independent alternative and expose optionally if feasible and adequate. | ACCEPTED | Must-C | SIWC and API if independently validated; optional independent alternative production Could (required eligibility/benchmark work), explicit paid authorization. |

### P7 — Integration management & validation

Evidence, permitted access, fallback and optional connections; source class gate independent of any named vendor. Dependencies: P0/P8/P9 and Technical Validation Plan; all external routes conditional.

| Requirement | Existing status | Primary priority | Scope / rationale / applicability |
|---|---|---|---|
| R-092 — Provide central integration management with permission scope, connection status, testing and disconnection. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-095 — Use bounded permitted recovery attempts, expose integration status and propose alternatives. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-097 — Before MVP inclusion, verify integration access, terms, costs, data quality, stability, limits and alternatives. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-103 — All integrations are optional; available capabilities depend on connected services. | ACCEPTED | Must | Connections optional for user, while permitted automated market coverage as capability is required via R-152; distinguish class-level viability from any named connector. |
| R-108 — Maintain an integration registry with feasibility status, access methods, restrictions, costs, evidence, verification date and alternatives. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-110 — Technical validation before final MVP inclusion | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |

### P8 — Security, privacy & incident control

Mandatory authentication, encryption, consent, scope, redaction and containment safety at every enabled boundary. Dependencies: Cross-cutting across all packages; validate before real data; P9 recovery/operations.

| Requirement | Existing status | Primary priority | Scope / rationale / applicability |
|---|---|---|---|
| R-126 — Require application authentication regardless of local/private-cloud deployment. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-127 — Securely persist integration credentials, support disconnection and revocation, never store secrets in public repositories/logs or expose to unauthorized clients. | ACCEPTED | Must | Protected credentials and revocation when integrations enabled; never expose tokens. |
| R-129 — Limit technical diagnostic log retention to a maximum of one year; separate recruitment and authorization history lifecycle, redact content and secrets. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-130 — Classify data and minimize AI context in a hybrid processing policy. Permit necessary career context and contact details (given name, surname, phone, email) to approved external models under permitted purposes/provider and security gates; restrict particularly sensitive content to approved local/manual processing and prohibit secrets in prompts. | ACCEPTED | Must | Contact details allowed only as necessary to approved provider/purpose, restricted sensitive content local/manual. Provider policy and real-data gate remain. |
| R-131 — Require single owner account and mandatory second-factor authentication in every deployment; no public registration for MVP. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-132 — Encrypt stored private data and communications. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-133 — Default one-time high-risk action authorization validity to 24 hours; invalidate at use, revocation or material change. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-134 — At integration disconnection revoke access and provide explicit keep/delete choice for imported data, with deletion impact disclosure and confirmation. | ACCEPTED | Must | Explicit preserve/delete on disconnect incl. impact; deletion not automatic. |
| R-135 — Treat external materials as untrusted content; flag suspected manipulation, block affected action and ask user for verification. External content cannot acquire privileges or override constraints. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-146 — Default interactive session inactivity lock after 30 minutes, authenticated unlock and mandatory 2FA policy; no implicit grant extension. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-147 — Stop affected functions/integrations and alert owner during suspected security incident; suspend all external and AI operations for serious/systemic or uncertain-scope threats until reviewed recovery. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-150 — Automated dependency/vulnerability checks before deployment and weekly security review; unresolved critical security findings block release. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |

### P9 — Durability, availability, UX & release operations

Keep core usable, recoverable, responsive and accessible; enforce quality before release. Dependencies: P0/P8 plus representative environments/benchmarks in session 09.

| Requirement | Existing status | Primary priority | Scope / rationale / applicability |
|---|---|---|---|
| R-136 — Create encrypted daily, on-demand and pre-risky-migration backups in private storage; verify restore. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-137 — Limit routine rolling backup retention to 30 days and disclose residual copies on deletion; prevent deleted data silently reappearing on restore. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-138 — Achieve RPO of at most 5 minutes of recorded changes lost after major failure. | ACCEPTED | Must | Strict RPO <= 5 min target; daily backup alone insufficient; feasibility/cost gate, no silent target reduction. |
| R-139 — Achieve RTO of at most 1 hour to restore core application access and data after major failure, excluding independent provider recovery time. | ACCEPTED | Must | Core RTO <= 1 h; independent provider recovery excluded; evidence before claim. |
| R-140 — Permit at most two retries after initial failed attempt for safe permitted transient operations. Respect provider limits, backoff, remaining budget/approval and verification of ambiguous side effects. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-141 — Observe and report core availability/interruption without fixed uptime-percentage target in MVP; distinguish external provider and intended local-device downtime. | ACCEPTED | Must | Observe interruptions; no fixed availability SLA in MVP. |
| R-142 — Target p95 <= 1 second for ordinary interactive core operations under representative conditions; exclude asynchronous AI/external fetch/bulk import and report separate latency. | ACCEPTED | Must | p95 <= 1 s ordinary core operations; scope/sample definitions session 09. AI/external/bulk separately measured. |
| R-143 — Support basic locally available manual/core functionality with unavailable internet or external services; no mandatory full offline cloud synchronization. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-144 — Target WCAG 2.2 AA for all scoped MVP UI. | ACCEPTED | Must | Whole scoped MVP WCAG 2.2 AA objective; no compliance claim before manual/automated test. |
| R-145 — Gate releases on automated core workflow, security and data-integrity tests and a backup/rollback plan for risky migrations. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-148 — Private status dashboard and notifications for faults, security, backup and cost events, retaining privacy and redaction. | ACCEPTED | Must | Included as a core control or capability within this package; detailed acceptance evidence follows existing requirement and session 09. |
| R-149 — Responsive desktop/mobile UI for scoped core workflows including review and approval. | ACCEPTED | Must | Responsive desktop and mobile core UI; no native app requirement. |

### P10 — Conditional communications & external calendar

Optional independently validated enrichment, not prerequisites for manual application tracking. Dependencies: P4/P5/P7/P8; TV-14–17, explicit send/write consent.

| Requirement | Existing status | Primary priority | Scope / rationale / applicability |
|---|---|---|---|
| R-090 — Read recruitment messages, propose status updates, prepare replies and send only with explicit authorization. | ACCEPTED | Should-C | Optional mailbox connection, only after independent provider/policy/security validation; exact send approval and manual fallback always mandatory. |
| R-106 — Allow full mailbox access with explicit consent; processing scope and privacy safeguards require separate approval. | ACCEPTED | Should-C | Full dedicated mailbox delegated read only if authorized/validated; minimized processing and privacy guard Must when enabled. |
| R-125 — Support dedicated recruitment-mailbox configuration for single-user MVP, excluding spam and irrelevant material from downstream recruitment processing, with consent and separate send authorization. | ACCEPTED | Should-C | Dedicated mailbox optional after validation; spam and irrelevant material excluded and consent/sending guard Must when enabled. |
| R-128 — Retain recruitment mailbox metadata, status, necessary excerpts and links to original messages by default; exclude full-message/attachment archival and irrelevant content by default. | ACCEPTED | Must-C | Mailbox data-minimization is mandatory safety gate whenever optional mailbox is enabled, not an obligation to enable mailbox itself. |
| R-158 — Include conditional optional mailbox read, proposed updates, reply preparation and send after separate explicit approval if validated. | ACCEPTED | Should-C | Optional mailbox after validation incl. separate send approval; manual draft/copy and tracking fallback. |

### P11 — Career Analytics

Measure outcomes and cost using available trustworthy events; no unsupported causal claims. Dependencies: P2/P3/P4/P6; sample and measurement definitions session 09.

| Requirement | Existing status | Primary priority | Scope / rationale / applicability |
|---|---|---|---|
| R-046 — Career Analytics: funnel, response rates, response times, source and document effectiveness, trends and improvement recommendations. | ACCEPTED | Must | Basic analytics (funnel/rates/times/source/document/cost) in scope via R-160. Advanced trends, AI strategic recommendations/predictive causation not first-MVP requirements. |
| R-160 — Include Career Analytics funnel, response rate/time, source/document effectiveness and costs from actual available evidence. | ACCEPTED | Must | Basic evidence-based analytics; not predictive/causal strategic guidance. |

### P12 — Explicit non-goals and Interview Coach placeholder

Protect first release from unrelated feature expansion while retaining approved placeholder. Dependencies: P0; no functional deferred modules; future reconsideration needs separate PO approval.

| Requirement | Existing status | Primary priority | Scope / rationale / applicability |
|---|---|---|---|
| R-043 — Interview Coach: listing-based questions and learning materials deferred beyond first MVP; placeholder only in first MVP. | DEFERRED | Won't | Functional Interview Coach explicitly excluded; R-048 placeholder only. |
| R-044 — Recruitment Tasks: storage of task content and deadline deferred beyond first MVP. | DEFERRED | Won't | Dedicated recruitment task content/deadline feature excluded; stage and basic recruitment reminders in R-157 remain. |
| R-045 — Company Intelligence: basic company information capability deferred beyond first MVP. | DEFERRED | Won't | Standalone Company Intelligence excluded; normal opportunity/employer identification permitted. |
| R-048 — First MVP includes an Interview Coach placeholder without functional interview preparation. | ACCEPTED | Must | Explicit simple placeholder only, no functional interview coaching. |
| R-049 — Career Strategy deferred beyond first MVP. | DEFERRED | Won't | Standalone Career Strategy deferred. |
| R-050 — Salary Research and Negotiation Coach deferred beyond first MVP. | DEFERRED | Won't | Salary Research and Negotiation Coach deferred. |
| R-051 — Standalone Skill Gap Analysis and Portfolio Management deferred beyond first MVP; opportunity-specific competency gap analysis remains accepted. | DEFERRED | Won't | Standalone Skill Gap Analysis and Portfolio Management deferred; opportunity-specific confirmed/potential fit Must (R-034/R-065). |
| R-165 — Exclude multi-user/public commercial onboarding and customer billing, native apps, full offline cloud sync, proactive ongoing career monitoring, unsupported auto-submission, agent marketplace and prior expressly deferred capabilities from first MVP. | ACCEPTED | Won't | Named excluded capabilities. Enforcing this scope boundary and permanent no-unauthorized-actions policy is Must. |

## Cross-package gates and ambiguities
- R-103 optional integrations vs R-152 automatic coverage: user need not connect any specific named provider; combined meaningful lawful automated coverage is a class-level release and viability gate. If coverage fails, manual pilot cannot be called complete MVP; ask PO to change scope, substitute permitted routes, or block the dependent release. No unauthorized alternative.
- R-122/R-162 dual AI: both routes must be offered if individually feasible and validated; if one fails, document and seek PO decision on scope/experiment; at least one authorized adequate AI route needed for accepted AI-assisted workflow. Free inference not promised. The independent alternative is required as a benchmark, not mandatory production route.
- R-090/R-106/R-125/R-128/R-158 mail: desired optional integration; if enabled its consent, minimization, privacy and exact send approval are hard constraints. External calendar/notification channels similarly conditional. Core tracking, internal calendar and in-app notifications do not depend on them.
- R-035/R-154 materials: CV + copyable form answers Must; on-demand letters and replies Should while still expected in desired MVP. Similarly interval-based recurrence R-032/R-037 is Should (material-change reanalysis remains Must), and accepted rule suggestion R-080 proposed Could; these and R-012 readiness are proposed trade-offs, not unilateral deferrals. PO can raise or clarify priorities. Advanced analytic trends/recommendations are not implied by basic R-160; status stage can represent interview/task without excluded standalone feature.
- R-143 basic local operation, not full disconnected remote sync; maintain non-AI operations independent of external failures. R-138 5-minute RPO stricter than daily backups; budget and recovery gates must be tested separately. RTO excludes independent provider restoration. No fixed uptime percentage.
- R-005–R-009/R-012/R-075 were historically PROPOSED. Their accepted overlapping directions are cross-referenced; no standalone unapproved commitment or commercial billing selection. At Q-174 approve priority treatment; preserve the historical status where not expressly resolved, and flag material remaining ambiguities. R-98/R-99 exact IDs retained.
- Security, retention, test/quality and cost gates always apply to enabled features regardless of MoSCoW. No release on critical security failures, no unauthorized charge/side effects, no fabricated claims, no public personal data.

## Approval
Q-174 pending. On explicit approval, record final priority assignments in REQUIREMENTS.md (retain historical statuses), close session 08, then session 09 defines measurements/benchmarks/acceptance and risks. No scope or architecture selected beyond explicit PO answers and approved priorities. 
