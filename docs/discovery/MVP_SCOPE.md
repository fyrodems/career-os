# MVP scope
Status: OPEN — session 08 started 2026-12-28 after explicit Q-158. Scope directions Q-159–Q-168 accepted; final package and priority mapping pending. Earlier explicit exclusions remain binding.
Candidate release strategy: prioritize a complete high-value workflow rather than delivering every candidate module partially. Validate against PO problems, feasibility, privacy constraints and measurable success criteria.
Prioritization method proposed: MoSCoW plus explicit rationale, dependencies, risk and expected user value.
Deferred from current phase: implementation, final stack, database design, automation configuration and personal data imports.
## Accepted directional constraints
- Single-user MVP, with future commercial intent.
- First value-delivery focus: job search and reusable knowledge.
- Outside active search, emphasize retaining knowledge; proactive ongoing career management is a later candidate.
- Target employment within less than six months with reduced manual browsing.
## Proposed non-goals
Multi-user accounts, billing, commercial onboarding and proactive ongoing career monitoring. These are not final scope decisions.
## Accepted problem priorities
P-002 (manual opportunity discovery), P-004 (CV tailoring), P-006 (expired listings). No internal ranking or final feature scope approved. Optimize both search speed and job quality. Measure time from active search start to signed contract.
Accepted efficiency targets and preference model: see product vision and R-013–R-014. These do not imply approval of specific features or technical implementation.

## Explicit PO exclusions from first MVP
- Functional Interview Coach deferred; placeholder only.
- Recruitment Tasks capability deferred.
- Company Intelligence capability deferred. Basic employer identification within a job listing is not excluded by this decision.

Additional explicit first MVP exclusions: Career Strategy, Salary Research, Negotiation Coach, standalone Skill Gap Analysis and Portfolio Management. Opportunity-specific fit analysis remains accepted.

## Session 08 scope method
Proposed prioritization: MoSCoW with rationale, dependencies, expected value, feasibility and effort/risk; record accepted decisions and map requirements to feature/service-independent scope. Distinguish MUST for an approved working MVP from conditional MUST (e.g. verified lawful source coverage) and optional independently validated integrations. Security controls, truthful evidence, consent, no personal data in public repo, budget/approval and validation gates cannot be bypassed to save scope. Technical stack, detailed architecture, database and automation setup remain deferred. Later session 09 fixes metrics and acceptance thresholds; technical validation before implementation resolves access and economic/recovery feasibility. A failed essential gate requires documented PO decision, not an unauthorized workaround.

### First-release workflow (ACCEPTED DIRECTION — Q-159)
Career Memory confirmed facts and independent master CV → start/resume one active Career Mission (multiple retained configurations) → authorized deterministic job retrieval/manual import, deduplicate and verify availability → fit and provenance → opportunity inbox/review → express interest → generate truthful tailored CV and selected materials → human document approval and separate per-action send/submission authorization or manual handoff → track outcome and reminders → pause/close mission while keeping history and knowledge reusable. This is accepted cohesive scope direction, not final implementation authorization. No job-listing AI extraction, paid task without approval, proactive follow-ups or automatic submission.

### Round 1 — initial questions (historical; see accepted answers below)
| ID | Scope area | Proposed recommendation | Trade-off / question |
|---|---|---|---|
| Q-159 | End-to-end workflow | Core search, preparation, approved/manual handoff and tracking outcomes; retain knowledge between searches. | Discovery + CV alone delivers earlier but leaves tracking fragmented; staged pilot not full scope. |
| Q-160 | Automated Job Radar | Meaningful verified coverage from permitted sources, measured against lawful market reference sample; manual fallback; PO decides if insufficient. | Manual-only pilot may test workflow but not solve browsing problem; demanding a specific provider may block release. |
| Q-161 | Career Memory | Editable structured confirmed facts, evidence/provenance and conflict approval; manual/doc import, validated AI-assisted elicitation if feasible; master CV separate, export/restore. | Minimal manual setup cheaper; broader profile integrations need rights. |
| Q-162 | CV and other materials | Truthful tailored CV, copyable form answers, on-demand cover letters/replies, review and manual handoff; separate send approval. | CV-only faster but more manual work; supported send/ATS integrations conditional and not automatic. |
| Q-163 | Orchestrator | Dashboard, state-aware chat, core task queue/status/approval/control and activity history, with cost and permission gates. | Defer chat or advanced task UX to reduce build effort; safety and basic transparency cannot be deferred. |

First-round answers subsequently accepted below; examples and remaining recommendations are not automatically approved. Future rounds: source/communication/calendar depth, document formats and editing scope, analytics, agent configuration, notification details, explicit deferred/non-goal list, priorities and dependencies. Security requirements remain binding wherever applicable to approved scope.

## Round 1 accepted scope — 2026-12-28
- Q-159/R-151: full assisted job search, from knowledge and mission through opportunity discovery/availability/fit/review, application preparation, explicit authorized submission where supported or manual handoff, and recruitment tracking. Retain knowledge/history on mission pause/completion. Prior excluded capabilities remain excluded (Interview Coach placeholder etc.).
- Q-160/R-152: **automated Job Radar is an essential MVP viability gate.** Meaningful coverage of relevant active jobs through one or more authorized and technically validated sources, evaluated against an agreed lawful reference sample. Manual import fallback remains mandatory direction but manual-only product is not an accepted completed MVP. Define threshold/benchmark session 09; test coverage, rights, stability, limits/cost before implementation; if inadequate, request PO decision to replace/re-scope or block release. No individual external service mandatory without separate approval/validation.
- Q-161/R-153: structured evidence/provenance, document import, manual edits and AI-assisted knowledge acquisition/elicitation subject to classification/permissions/technical validation. User-confirmed facts required before CV use; preserve separate master CV and portability.
- Q-162/R-154: tailored CV, application form answers, optional on-demand cover letters and replies to recruitment emails. Distinguish replies from deferred proactive follow-up; no send/submission without separate explicit authorization. For unsupported ATS, prepare materials and copyable answers, redirect and user confirms actual send.
- Q-163/R-155: integrated dashboard, contextual AI chat, AI Task Center, activity history and managed consent/authorizations. Scope depth includes previously approved queue/status/progress/dependencies and pause/cancel/resume controls; no final screen or agent architecture selected. Cost, privacy, action safety, provider outage and task transparency remain requirements.

## Round 2 — initial proposals (historical; see accepted answers below)
| ID | Area | Proposed recommendation | Trade-off |
|---|---|---|---|
| Q-164 | Job Radar and Career Mission depth | Retain configs and one active mission; standard/custom criteria; scheduled/on-demand retrieval, verification/dedup/fit, inbox, daily digest and optional high-fit alerts. | Defer digest/alerts if needed; core automatic coverage gate remains. |
| Q-165 | Application Manager depth | Detailed stage/timeline, status history, deadlines/reminders, submitted CV snapshot, manual edits and proposed updates from approved integrations. | Manual-only tracking is simpler if mail unavailable; dedicated recruitment tasks and interview coaching still excluded. |
| Q-166 | Dedicated mailbox | Optional validated full recruitment read/suggestions/on-demand reply and explicitly authorized send; manual workflow independent. | Read-only and copyable draft handoff lower scope; complete mail integration needs consent/policy/technical gates. |
| Q-167 | Calendar | Internal calendar/reminders and optional validated external calendar event integration; external writes approved. | Internal-only more portable and lower scope; reminder list alone less convenient. |
| Q-168 | Career Analytics | Basic funnel, response rate/time, source/document effectiveness and time/cost summaries from available evidence. | Counts and cost only simpler; advanced analytics/AI recommendations imply more data and assumptions. |

Final priority mapping, conditional integration inclusion, exclusions, remaining scope questions and PO sign-off pending. No implementation or tests.

## Round 2 accepted scope — 2026-12-28
- Q-164/R-156: Full Job Radar: one active Career Mission, retained configurations, standard/custom criteria, scheduled/on-demand discovery, availability verification, deduplication and fit, source trail, central inbox, daily digest and optional high-fit alerts. Automated relevant market coverage remains mandatory; no source access/AI extraction violations.
- Q-165/R-157: detailed Application Manager statuses/timeline, deadlines/reminders, immutable actually submitted CV, manual status updates and proposed updates from permitted validated integrations. Dedicated recruitment-task materials and functional Interview Coach remain excluded; status can represent interview/task without dedicated capability.
- Q-166/R-158: optional validated dedicated recruitment mailbox read, suggested status updates, draft on-demand replies and send after explicit separate approval. No real-data access, automatic forwarding, unattended send, or user connection mandated. Manual tracking/draft copy independent.
- Q-167/R-159: internal calendar and reminders in MVP; optional independently validated external event synchronization/write integration under explicit authorization. No automatic invitations; internal workflow independent.
- Q-168/R-160: Career Analytics basic funnel, response rates/times, source/document effectiveness and cost metrics, report unavailable metrics and sample limitations. Advanced predictive analytics, causal attribution or AI-generated strategy not implied.

## Round 3 — Q-169–Q-173 (OPEN; recommendations only)
| ID | Area | Proposed recommendation | Trade-off |
|---|---|---|---|
| Q-169 | Document editing/output | Editable content, configurable templates, preview, PDF/DOCX output; master CV separated and submitted immutable snapshot; manual/AI edits. | Full visual editor significant design/rendering scope; fixed template reduces flexibility. Import/exchange and rendering validation remain required. |
| Q-170 | AI routes | Both sanctioned SIWC and API if independently validated; test independent alternative and optionally expose if adequate/feasible. | Requiring third production route may increase effort; alternative benchmark does not guarantee inclusion; paid approval and cap remain. |
| Q-171 | Agent settings | Task-specific model/automation/budget settings and editable agent instructions with history, safe trial and rollback, higher-level safety rules immutable. | Simpler settings could defer advanced configuration; custom agents/marketplace broader scope. |
| Q-172 | Notification channels | In-app notifications, optional validated external channels for owner after consent; digest/reminders and security/cost alerts retained. | In-app only lower complexity; multi-channel delivery requires privacy/permission checks. |
| Q-173 | Additional explicit non-goals | Multi-user/public commercial onboarding/billing, native mobile apps, full offline cloud sync, proactive ongoing monitoring, unsupported auto-submission, agent marketplace; preserve previous express exclusions and permanent safety rules. | Can revisit later; no unauthorized access/submission permitted even in future. |

No final prioritization/matrix accepted yet. After answers, propose MoSCoW mapping across all requirements and explicit conditional gates, dependencies and non-goals for PO sign-off. No implementation or tests.
