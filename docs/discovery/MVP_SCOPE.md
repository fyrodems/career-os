# MVP scope
Status: OPEN — session 08 started 2026-12-28 after explicit Q-158. No final feature/module scope approved beyond earlier explicit directional constraints and exclusions.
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

### Candidate first-release workflow (PROPOSED)
Career Memory confirmed facts and independent master CV → start/resume one active Career Mission (multiple retained configurations) → authorized deterministic job retrieval/manual import, deduplicate and verify availability → fit and provenance → opportunity inbox/review → express interest → generate truthful tailored CV and selected materials → human document approval and separate per-action send/submission authorization or manual handoff → track outcome and reminders → pause/close mission while keeping history and knowledge reusable. This is a proposed cohesive scope, not final authorization. No job-listing AI extraction, paid task without approval, proactive follow-ups or automatic submission.

### Round 1 — Q-159–Q-163 (OPEN)
| ID | Scope area | Proposed recommendation | Trade-off / question |
|---|---|---|---|
| Q-159 | End-to-end workflow | Core search, preparation, approved/manual handoff and tracking outcomes; retain knowledge between searches. | Discovery + CV alone delivers earlier but leaves tracking fragmented; staged pilot not full scope. |
| Q-160 | Automated Job Radar | Meaningful verified coverage from permitted sources, measured against lawful market reference sample; manual fallback; PO decides if insufficient. | Manual-only pilot may test workflow but not solve browsing problem; demanding a specific provider may block release. |
| Q-161 | Career Memory | Editable structured confirmed facts, evidence/provenance and conflict approval; manual/doc import, validated AI-assisted elicitation if feasible; master CV separate, export/restore. | Minimal manual setup cheaper; broader profile integrations need rights. |
| Q-162 | CV and other materials | Truthful tailored CV, copyable form answers, on-demand cover letters/replies, review and manual handoff; separate send approval. | CV-only faster but more manual work; supported send/ATS integrations conditional and not automatic. |
| Q-163 | Orchestrator | Dashboard, state-aware chat, core task queue/status/approval/control and activity history, with cost and permission gates. | Defer chat or advanced task UX to reduce build effort; safety and basic transparency cannot be deferred. |

Do not treat examples or recommendations as accepted scope. First-round PO answers pending. Future rounds: source/communication/calendar depth, document formats and editing scope, analytics, agent configuration, notification details, explicit deferred/non-goal list, priorities and dependencies. Security requirements remain binding wherever applicable to approved scope.
