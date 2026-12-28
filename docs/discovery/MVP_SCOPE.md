# MVP scope
Status: ACCEPTED — Q-174 / D-185 approved Q-159–Q-173 scope, consolidated priorities, dependencies, conditional gates and exclusions, 2026-12-28. No architecture, implementation or technical validation approved.
Candidate release strategy: prioritize a complete high-value workflow rather than delivering every candidate module partially. Validate against PO problems, feasibility, privacy constraints and measurable success criteria.
Prioritization method proposed: MoSCoW plus explicit rationale, dependencies, risk and expected user value.
Deferred from current phase: implementation, final stack, database design, automation configuration and personal data imports.
## Accepted directional constraints
- Single-user MVP, with future commercial intent.
- First value-delivery focus: job search and reusable knowledge.
- Outside active search, emphasize retaining knowledge; proactive ongoing career management is a later candidate.
- Target employment within less than six months with reduced manual browsing.
## Initial proposed non-goals (historical; see accepted scope below)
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

Scope, priority mapping and exclusions approved; individual integration inclusion remains conditional on independent Technical Validation; quality and acceptance metrics in session 09. No implementation or tests.

## Round 2 accepted scope — 2026-12-28
- Q-164/R-156: Full Job Radar: one active Career Mission, retained configurations, standard/custom criteria, scheduled/on-demand discovery, availability verification, deduplication and fit, source trail, central inbox, daily digest and optional high-fit alerts. Automated relevant market coverage remains mandatory; no source access/AI extraction violations.
- Q-165/R-157: detailed Application Manager statuses/timeline, deadlines/reminders, immutable actually submitted CV, manual status updates and proposed updates from permitted validated integrations. Dedicated recruitment-task materials and functional Interview Coach remain excluded; status can represent interview/task without dedicated capability.
- Q-166/R-158: optional validated dedicated recruitment mailbox read, suggested status updates, draft on-demand replies and send after explicit separate approval. No real-data access, automatic forwarding, unattended send, or user connection mandated. Manual tracking/draft copy independent.
- Q-167/R-159: internal calendar and reminders in MVP; optional independently validated external event synchronization/write integration under explicit authorization. No automatic invitations; internal workflow independent.
- Q-168/R-160: Career Analytics basic funnel, response rates/times, source/document effectiveness and cost metrics, report unavailable metrics and sample limitations. Advanced predictive analytics, causal attribution or AI-generated strategy not implied.

## Round 3 — initial proposals (historical; see accepted answers below)
| ID | Area | Proposed recommendation | Trade-off |
|---|---|---|---|
| Q-169 | Document editing/output | Editable content, configurable templates, preview, PDF/DOCX output; master CV separated and submitted immutable snapshot; manual/AI edits. | Full visual editor significant design/rendering scope; fixed template reduces flexibility. Import/exchange and rendering validation remain required. |
| Q-170 | AI routes | Both sanctioned SIWC and API if independently validated; test independent alternative and optionally expose if adequate/feasible. | Requiring third production route may increase effort; alternative benchmark does not guarantee inclusion; paid approval and cap remain. |
| Q-171 | Agent settings | Task-specific model/automation/budget settings and editable agent instructions with history, safe trial and rollback, higher-level safety rules immutable. | Simpler settings could defer advanced configuration; custom agents/marketplace broader scope. |
| Q-172 | Notification channels | In-app notifications, optional validated external channels for owner after consent; digest/reminders and security/cost alerts retained. | In-app only lower complexity; multi-channel delivery requires privacy/permission checks. |
| Q-173 | Additional explicit non-goals | Multi-user/public commercial onboarding/billing, native mobile apps, full offline cloud sync, proactive ongoing monitoring, unsupported auto-submission, agent marketplace; preserve previous express exclusions and permanent safety rules. | Can revisit later; no unauthorized access/submission permitted even in future. |

Round 3 and consolidated priority matrix subsequently accepted by Q-174; no implementation or tests.

## Round 3 accepted scope — 2026-12-28
- Q-169/R-161: content editing, configurable templates, preview and PDF/DOCX output; independent master, one current tailored working CV per opportunity, immutable sent snapshot, manual/AI-directed editing. Full drag-and-drop layout editor not scoped. Existing import/exchange support retained; exact render compatibility/quality to validate.
- Q-170/R-162: both sanctioned SIWC and OpenAI API if independently validated; test one independent alternative, optionally expose if feasible and adequate quality. No automatic paid switch, actual account entitlement, access or cost assumed. Existing PLN 50 cap, PLN 40 warning, approval and deliberate API cost experiment remain.
- Q-171/R-163: agent instructions/models/automation/budget configuration, version history, side-effect-free test and compare, restore earlier settings; highest-level safety/authorization constraints immutable; no custom agent marketplace.
- Q-172/R-164: in-app notifications/digest/reminders and optional independently validated external owner channels; no blanket external send permission, apply minimization/consent/security. 
- Q-173/R-165: additional first-MVP non-goals approved — multi-user/public commercial onboarding/billing, native mobile apps, full disconnected cloud synchronization, proactive ongoing career monitoring, unsupported auto-submission, agent marketplace; prior explicit exclusions unchanged. Unauthorized application/contact, data publication, fabricated claims, forbidden access and secret disclosure remain prohibited permanently, not merely deferred.

## Consolidated first-MVP scope (accepted; Q-174 approved)
| Capability area | Core scope | Conditional / deferred boundary |
|---|---|---|
| Career Memory | Structured editable confirmed knowledge, source evidence/provenance/conflict resolution, import, AI acquisition, knowledge inbox, complete portable knowledge/document/history export/import; independent master CV. | Authorized external model only for permitted minimized context; direct external profile integrations not mandatory. |
| Career Mission & Job Radar | One active mission, retained configs, hard/soft/flexible criteria, permitted automatic scheduled/on-demand discovery and manual import, dedup/availability/fit rationale, central inbox/saved/rejected, digest, reminders and high-fit alerts. | Combined meaningful authorized automated coverage is **mandatory gate**. Individual boards/aggregators conditional; no job-source AI extraction. Recurrence interval behavior approved priority Should; material changes Must. |
| CV Lab | One current evidence-based tailored CV per opportunity, separate master, document editor/templates/preview PDF/DOCX, copyable form answers, on-demand letters/replies, user review and manual form handoff. | Letter/reply capability approved Should; external submission only if independently authorized and explicitly approved; unsupported forms user sends and confirms. |
| Application Manager | Detailed recruitment stages/timeline, immutable sent CV, deadlines/reminders/internal calendar, manual updates. | Validated optional mailbox read/proposed status/reply/approved send and external calendar (Should-C); no dedicated recruitment task content or functional interview coach. |
| Orchestrator & AI Task Center | Dashboard, state-aware chat, specialized task delegation concept, task list/status/dependency/priority/controls, consent management, activity and cost history, agent/model/automation/budget settings and test/rollback. | Both authorized SIWC/API if feasible; independent alternative benchmark required, production exposure Could. Feedback-to-persistent-rule suggestions approved priority Could; no agent marketplace. |
| Career Analytics | Recruitment funnel, response rate/time, source/document effectiveness, cost evidence; unknown/limited samples explicit. | Advanced predictive/strategy recommendations not scoped. No causal inference without evidence. |
| Cross-cutting | Owner authentication and 2FA, encryption, consent/privacy, private data/portability/recovery, safe retries/incident containment, RPO 5 minutes, core RTO 1 hour, p95 <= 1 second, WCAG 2.2 AA, responsive, private monitoring/release gates. | No fixed uptime percentage for MVP; quantified targets are accepted, not verified claims; security/budget gates mandatory. |

### Explicit non-goals
- Functional Interview Coach (placeholder included), dedicated Recruitment Tasks materials, standalone Company Intelligence, Career Strategy, Salary Research, Negotiation Coach, standalone Skill Gap Analysis, Portfolio Management.
- Multi-user accounts/public registration/commercial onboarding/customer billing, native apps, full offline cloud sync, proactive monitoring between searches, agent marketplace, full visual drag-and-drop document editor not selected.
- Automated proactive recruiter follow-up drafting not selected (incoming reply drafts permitted). Unsupported automated form submission excluded; unauthorized submissions, recruiter contact, data publication, fabricated claims, credential leakage or prohibited source access always disallowed.

### Requirement priorities and release conditions (ACCEPTED Q-174; technical gates pending)
See the [34 consolidated requirements](REQUIREMENTS.md), [MVP Priority Matrix](MVP_PRIORITY_MATRIX.md), [18 decision cards](DECISION_REGISTER.md) and [traceability matrix](TRACEABILITY_MATRIX.md); all 165 source IDs and original dependency packages are preserved in [historical requirements](REQUIREMENTS_HISTORY.md) and [historical priority matrix](MVP_PRIORITY_MATRIX_HISTORY.md). PO authorized documentation consolidation (D-184), then approved the consolidated scope and priorities (D-185/Q-174) without reduction. Primary classifications: 147 Must, 3 Must-C, 3 Should, 4 Should-C, 1 Could, 7 Won't. Counts include refinements/duplicate concerns across sessions, not 165 implementation features. Must-C is mandatory when independently proven/eligible; Should-C is desirable optional validated connector. Mixed requirements list component-level priority; alternative model exposure and optional channels are not automatically blocking. Q-174 approved these priorities; historical requirement statuses preserved.
- Essential gates: approved Discovery, lawful meaningful automated market coverage via any validated permitted sources, viable authorized AI route for core AI-assisted workflow, portably verified career knowledge and end-to-end truthful/approved workflow, privacy/cost/security, specified recoverability, accessibility/performance/release checks. If essential feasibility fails or costs are disproportionate, ask PO to substitute, reduce scope or block; do not lower requirements by silence.
- Conditional desired integrations: SIWC and API individually, mailbox, external calendar/owner notifications, eligible independent model. Manual workflow remains available and connection is optional; no specific job portal required. Coverage class is mandatory notwithstanding optional individual connectors.
- Sequence: validate rights/coverage/AI and recovery/cost first; foundational private identity/data/consent; synthetic manual pilot (not completed MVP); integrated Job Radar/CV/handoff/tracking; depth/conditional integrations and analytics; release/acceptance; 30-active-day MVP economic evaluation with weekly cost reviews. Detailed roadmap in session 10.
- Session 09 will establish market reference/target, matching and availability measures, timing/sample/quality targets and acceptance definitions; session 10 architecture handoff. No new test, spend, credential, service or implementation activated. No final stack or timeline.

Q-174 ACCEPTED: consolidated scope, 18 decision cards, unchanged source priority assignments and unresolved feasibility/measurement gates approved. Session 08 closed; session 09 open. No implementation or technical results.
