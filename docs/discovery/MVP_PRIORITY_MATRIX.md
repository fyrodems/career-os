# MVP Priority Matrix — consolidated view

Status: ACCEPTED — Q-174 / D-185, 2026-12-28. Consolidated priorities and component-level caveats approved; D-184 documentation consolidation preserved. Use [consolidated requirements](REQUIREMENTS.md), [MVP scope](MVP_SCOPE.md), [decision register](DECISION_REGISTER.md) and [traceability](TRACEABILITY_MATRIX.md). The full original [165-source MoSCoW matrix](MVP_PRIORITY_MATRIX_HISTORY.md) remains intact, including component-level exceptions, rationale and delivery packages P0–P12. 

## Interpretation

Must = required capability/safety or governance, subject to acceptance/feasibility gates. Must-C = independently eligible mandatory component (or mandatory safeguard when applicable); Should = desired capability, any deferral requires explicit PO decision; Should-C = optional independently validated connector, not prerequisite for manual flow; Could = approved optional priority for enhancement, with long-term direction retained; Won't = explicitly excluded first-release functionality. Enforcement of exclusions and permanent safety rules remains Must. Neither group-level aggregation nor user-optional activation changes component priorities. A mixed group is not an all-Must feature. Original statuses retained. No automatic deferral or scope changes approved. Approved priorities retain all source-level and split component exceptions; historical priority proposal is immutable.

## Consolidated priorities and dependencies

The 34 grouped requirements replace repetitive planning rows. Primary group components below are the set of original primary priorities; component exceptions from the detailed matrix also apply (for example mail/calendar/notifications conditional or letters optional).

| Group | Requirement | Approved components | Applicability / priority exceptions | Related dependencies (functional, not architecture) |
|---|---|---|---|---|
| CR-01 | Product governance and single-user scope | Must + Should | R-012: Future readiness/configuration rather than hardcoding one person. Personal identity/settings still configurable; no public registration or multi-user infrastructure in MVP. Original PROPOSED status retained. | Discovery exit; all groups |
| CR-02 | Truthful career evidence | Must | R-005: Core evidence requirement reinforced by R-027/R-055/R-153; original PROPOSED status retained until explicit reconciliation. | CR-03, CR-19, CR-27 |
| CR-03 | Career Memory | Must | All mapped source obligations and acceptance gates retained. | CR-02, CR-04, CR-19, CR-27 |
| CR-04 | Data portability and lifecycle | Must | All mapped source obligations and acceptance gates retained. | CR-03, CR-27, CR-30 |
| CR-05 | Career Mission | Must | All mapped source obligations and acceptance gates retained. | CR-03, CR-19 |
| CR-06 | Automated opportunity discovery and coverage | Must | R-039: Aggregate lawful market coverage required, individual named sources conditional, not all boards mandatory. R-156: Full Job Radar scope, daily digest and configurable high-fit alerts; individual source/notification connectors conditional. | CR-05, CR-07–10, CR-24–25 |
| CR-07 | Deterministic extraction and reuse | Must | All mapped source obligations and acceptance gates retained. | CR-06, CR-08–09, CR-23 |
| CR-08 | Opportunity integrity and details | Must | All mapped source obligations and acceptance gates retained. | CR-06–07, CR-09 |
| CR-09 | Fit analysis | Must | All mapped source obligations and acceptance gates retained. | CR-02–05, CR-08 |
| CR-10 | Recommendation inbox and recurrence | Must + Should | R-017: Inbox and daily digest included; high-fit alerts optional for user, scope includes configurable in-app alerts; external channels Should-C. R-032: Recurring presentation of already encountered opportunities is desired; material changes must still trigger correct re-analysis per R-094. Exact recurrence interval TBD; defer interval-based resurfacing only by PO-approved trade-off. R-037: Interval-based repeat recommendations desired; material-change detection and affected match reanalysis remain Must under R-094. Define recurrence cadence before release; any deferral requires PO decision. | CR-05–09, CR-33 |
| CR-11 | Application documents | Must | R-006: Preserve master and immutable submitted copy (R-041/R-062/R-161); original wording PROPOSED; no multiple current working versions. R-035: CV/form answers Must; on-demand cover letters and recruiter replies Should (within accepted desired scope, defer only PO decision); no proactive follow-up; sending separately approved. R-154: CV/form answers Must, on-demand letters/replies Should within desired scope; manual handoff and explicit consent. | CR-02–03, CR-08–09, CR-19, CR-22 |
| CR-12 | Application handoff | Must | All mapped source obligations and acceptance gates retained. | CR-11, CR-19, CR-24–25 |
| CR-13 | Recruitment tracking | Must | R-019: Manual tracking must work; integrated status proposals Should-C only once mailbox/other approved connector passes. R-157: Detailed timeline/snapshots/manual status/reminders; proposed updates from validated integrations Should-C. | CR-11–12, CR-15, CR-19 |
| CR-14 | Recruitment mailbox | Must-C + Should-C | R-090: Optional mailbox connection, only after independent provider/policy/security validation; exact send approval and manual fallback always mandatory. R-106: Full dedicated mailbox delegated read only if authorized/validated; minimized processing and privacy guard Must when enabled. R-125: Dedicated mailbox optional after validation; spam and irrelevant material excluded and consent/sending guard Must when enabled. R-128: Mailbox data-minimization is mandatory safety gate whenever optional mailbox is enabled, not an obligation to enable mailbox itself. R-158: Optional mailbox after validation incl. separate send approval; manual draft/copy and tracking fallback. | CR-13, CR-19, CR-24–25, CR-27 |
| CR-15 | Recruitment calendar and deadlines | Must | R-096: Internal calendar/reminders Must; external Google/Outlook event integration Should-C; any write explicitly approved. R-159: Internal calendar and reminders Must; external calendar Should-C and event write authorization Must when enabled. | CR-13, CR-19, CR-24–25 |
| CR-16 | Career Analytics | Must | All mapped source obligations and acceptance gates retained. | CR-06, CR-11, CR-13, CR-20, CR-23 |
| CR-17 | Contextual orchestration | Must | All mapped source obligations and acceptance gates retained. | CR-03, CR-18–23 |
| CR-18 | Task state and execution controls | Must | All mapped source obligations and acceptance gates retained. | CR-19–23, CR-29 |
| CR-19 | Human control and authorizations | Must | All mapped source obligations and acceptance gates retained. | CR-26–28; all external actions |
| CR-20 | Audit and explainability | Must | All mapped source obligations and acceptance gates retained. | CR-19, CR-23, CR-27 |
| CR-21 | Agent and automation configuration | Must + Could | R-078: Automation and in-app notification controls; external channels conditional. R-080: Persistent rules suggested from corrections are approved product direction; propose optional first-MVP enhancement, distinct from Must configurable instructions/history/rollback (R-163). Deferral requires PO approval. | CR-17–20, CR-22–23, CR-28 |
| CR-22 | AI access, portability and alternatives | Must + Must-C | R-008: Core state, portability, audit/reproducibility supported by later accepted directions; broad modularity wording remains PROPOSED, no technical architecture selected. R-069: Portable task/model selection and context. Actual individual provider availability conditional. R-111: Non-AI operation Must; alternate independent model in production Could if adequate/feasible; alternative benchmark required R-117. R-121: One alternative benchmark/license/cost/quality comparison required; production exposure Could if feasible. R-122: Both SIWC and API in MVP if each is independently eligible, validated and approved; at least one viable sanctioned AI path for core scope, if not seek PO decision. Intentional API-cost experiment after release; no paid approval implied. R-162: SIWC and API if independently validated; optional independent alternative production Could (required eligibility/benchmark work), explicit paid authorization. | CR-19, CR-24–25, CR-27 |
| CR-23 | AI budget, efficiency and experiment | Must | R-009: Manual work reduction with mandatory human boundaries; broad original wording PROPOSED, later accepted workflow scope is binding. R-075: Historical provisional wording; resolved MVP budget direction covered by R-101/R-104/R-112. No standalone billing or customer credit feature; original PROPOSED status retained. | CR-19–22, CR-27 |
| CR-24 | Integration management and credential lifecycle | Must | R-103: Connections optional for user, while permitted automated market coverage as capability is required via R-152; distinguish class-level viability from any named connector. | CR-25–28; all external adapters |
| CR-25 | Technical validation gates | Must | All mapped source obligations and acceptance gates retained. | Discovery exit; CR-24, CR-27–28, CR-30 |
| CR-26 | Owner authentication and session safety | Must | All mapped source obligations and acceptance gates retained. | CR-27–28; all deployments |
| CR-27 | Data privacy and encryption | Must | All mapped source obligations and acceptance gates retained. | CR-19, CR-24, CR-26; all private data |
| CR-28 | Security threats and incident response | Must | All mapped source obligations and acceptance gates retained. | CR-19, CR-26–27, CR-32 |
| CR-29 | Degraded operation and bounded retries | Must | All mapped source obligations and acceptance gates retained. | CR-18, CR-19, CR-23–25 |
| CR-30 | Backup and disaster recovery | Must | All mapped source obligations and acceptance gates retained. | CR-27, CR-29, CR-32 |
| CR-31 | Responsive, accessible and efficient UX | Must | All mapped source obligations and acceptance gates retained. | CR-05–18, CR-26–30 |
| CR-32 | Release testing and rollback | Must | All mapped source obligations and acceptance gates retained. | CR-25–31; all release gates |
| CR-33 | Owner notifications and operational status | Must | R-164: In-app notifications Must, external channels Should-C if validated/consented. | CR-10, CR-13, CR-15, CR-20, CR-23, CR-24 |
| CR-34 | First-release non-goals and placeholder | Must + Won't | R-043: Functional Interview Coach explicitly excluded; R-048 placeholder only. R-044: Dedicated recruitment task content/deadline feature excluded; stage and basic recruitment reminders in R-157 remain. R-045: Standalone Company Intelligence excluded; normal opportunity/employer identification permitted. R-049: Standalone Career Strategy deferred. R-050: Salary Research and Negotiation Coach deferred. R-051: Standalone Skill Gap Analysis and Portfolio Management deferred; opportunity-specific confirmed/potential fit Must (R-034/R-065). R-165: Named excluded capabilities. Enforcing this scope boundary and permanent no-unauthorized-actions policy is Must. | CR-01, CR-19; all modules |

## Auditable source-level counts (unchanged)

| Original primary class | Records |
|---|---:|
| Must | 147 |
| Must-C | 3 |
| Should | 3 |
| Should-C | 4 |
| Could | 1 |
| Won't | 7 |
| Total | 165 |

Counts are source records, not separate features or work estimates. 34 groups: 28 groups have only Must as their original primary classes; 6 groups mix or carry conditional/optional/deferred primary classes. Even Must-only groups can include split optional components from the original matrix.

## Suggested delivery slices (same approved direction, schedule/architecture not selected)

1. **Pre-implementation validation:** CR-25, CR-06, CR-22, CR-23, CR-30: lawful aggregate coverage, sanctioned provider eligibility (Free/Plus/API/alternative), cost/quality, privacy, local/cloud and recovery feasibility. Failed essential gate requires PO decision.
2. **Foundation and synthetic workflow:** CR-01–05, CR-17–28 and CR-29–32 applicable foundations: owner auth, protected data, consent, knowledge and task flow, manual pilot. Manual-only pilot not completed MVP.
3. **End-to-end value:** CR-06–13 with daily inbox/fit, materials, approved/manual handoff, tracked application; internal calendar CR-15 and contextual workflow CR-17–21.
4. **Depth, optional connections, analytics:** CR-14–16, CR-21–24, CR-33: both validated SIWC/API if feasible, optional verified external mail/calendar/notification channels, full configuration/digest/analytics. Keep explicit non-goals CR-34. No production alternative required if benchmark fails.
5. **Acceptance and release:** CR-25–32 across all groups, representative synthetic then controlled private tests and acceptance of all scoped obligations; no claim of tests executed or spending approved.
6. **Operational evaluation:** CR-23, CR-16, CR-31: 30 active usage days and weekly costs, deliberate API cash-cost measurement with permission, distinguish subscription and full TCO, actual workflow outcomes. Post-release evaluation, not pre-release 30-day usage requirement.

Q-174 ACCEPTED. Priorities approved; quality and acceptance planning approved Q-184; actual validation and release acceptance remain outstanding, coverage threshold to set after measured baseline. The historical matrix is the exact approved priority baseline as proposed at the time, not evidence that any gate has passed.

Session 09 refinements (D-186–D-188): 80% relevant assessed confirmed recommendations; measure permitted coverage before setting the threshold and decide applicability before dependent implementation; unverified availability separate labeled digest section. No product KPI for preparation-time reduction nor a global numerical AI quality threshold. Preserve task suitability benchmarks, mandatory safety/evidence/usability gates and full economics diagnostics. No priority/feature reduction.
Round 2 refinements (Q-180–Q-183/D-189–D-190): maximum 24h verified availability; optional feedback and periodic representative sample for 80% relevance; all applicable Must gates/core workflows pass, no critical/high-impact core/security/privacy/data issues, nonblocking defects only documented and PO accepted. Automated tests, joint E2E and separately authorized private checks then explicit release sign-off. See [MVP Acceptance Plan](MVP_ACCEPTANCE_PLAN.md) and [Risk Register](RISK_REGISTER.md) (Q-184 accepted for planning, actual gates not passed). No change to priority classes.
Session 10 Q-185–Q-189/D-193–D-195 accepted: feasible architecture comparison favors low TCO, maintenance simplicity, practical access and portability/familiar technology; stage approval, small tested PRs and stage sign-off; PLN 10 validation API sub-cap inside PLN 50 monthly (separate paid consent); public code/docs with private data/runtime. See [final roadmap](ROADMAP_ARCHITECTURE_HANDOFF.md) and [Technical Validation Handoff](TECHNICAL_VALIDATION_HANDOFF.md); unchanged scope and priorities. Q-190/D-197 accepted; Discovery complete, Technical Validation NOT STARTED per PO. No actual validation or implementation approval.
