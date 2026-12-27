# AI & Automation
Status: ACCEPTED — AI and automation discovery approved
Session 05. Discover autonomy boundaries, approval scope, provider portability, uncertainty and failure handling, and activity transparency (Q-069–Q-073). Existing rules: no unauthorized application submission, no fabricated claims, approval before using unconfirmed facts in CVs, document approval separate from submission authorization. No automation configuration or implementation.

## Accepted autonomy and control
- Adopt L1 autonomous discovery, availability checks, fit analysis, deduplication and reminders; L2 human approval of prepared documents, new confirmed facts and goal/preference changes; L3 explicit authorization for submission, recruiter contact and permanent deletion; L4 prohibit fabrication, unauthorized applications and publication of private data. Existing interest gate for document preparation remains binding.
- Submission authorization applies only to the specific application and approved content; material changes require renewed authorization.
- Support switching AI providers and selecting different models for different tasks without loss of knowledge or configuration.
- Use bounded recovery attempts and alternative methods within existing permissions; report unresolved problems and possible actions.
- Expose activity history, statuses, errors, sources, costs, decision rationales and approvals. Cost availability and log retention remain open.
Next: Q-074–Q-078. Approval expiry, material-change criteria, recovery limits, cost availability and log retention remain open. No provider or implementation selected.

## Orchestration and continuity
- Configurable discovery frequency per source plus on-demand discovery.
- Orchestrator delegates tasks to specialized agents.
- Persist progress and resume automatically when safe; otherwise request user decision.
- Monthly and task budgets, warnings and approval before exceeding budget selected provisionally; PO requests further cost and commercialization analysis due to recurring credit purchase friction. API economics and billing model remain open.
- Retrieve relevant knowledge and task state from persistent sources; pass only necessary context.
## Open economic feasibility
PO raised concern that recurring credit purchases may undermine commercial adoption and questioned API economics. Do not treat API rejection or a billing model as approved. Compare subscription-funded API, BYOK, local models, self-hosted models and hybrid execution; assess unit economics, licensing, quality and operational costs in feasibility. Proposed: separate internal cost controls from customer billing and avoid unnecessary model calls for deterministic operations. No provider selected.
Next: Q-079–Q-083.

## Accepted cost-efficiency and automation direction
- Defer selection of customer billing model; no pricing model approved.
- Minimize unnecessary AI calls; use deterministic mechanisms where appropriate.
- Compare commercial APIs, local models, self-hosting, BYOK and hybrid execution during feasibility.
- Provide global and individual automation controls and configurable notifications.
- Continue AI and automation discovery for another round.
Q-077 remains open. Q-079 billing selection deferred. Q-081 is a feasibility analysis commitment, not an implementation requirement for all five options. Next: Q-084–Q-088. No automation configured.

## Accepted validation, adaptation and task controls
- Validate agent outputs with automated rules and additional AI review for high-risk tasks; existing human approvals remain mandatory.
- Propose persistent behavioral rules from user corrections; require user approval before applying them.
- Allow configurable agent instructions with change history and protection of higher-level safety rules.
- Verify ambiguous external action outcomes before retrying; stop and request user decision if uncertainty persists.
- Provide AI Task Center with task list, progress, queue, dependencies, errors, pause, cancellation and resume controls.
AI Task Center, Activity Log and agent configuration are distinct conceptual responsibilities, not mandated separate screens or services. AI review does not replace human authorization. High-risk classification, retry limits, cancellation semantics and MVP depth remain open. Next: Q-089–Q-093.

## Final accepted decisions
- Support configurable authorization expiry and revocation before execution.
- Orchestrator prioritizes tasks and accounts for dependencies; user can manually reorder tasks.
- Expose results, concise rationales, sources, assumptions and uncertainty.
- Provide side-effect-free agent configuration testing, result comparison and rollback.
- Approve AI and automation discovery; carry unresolved economic feasibility into session 06.
Q-077 remains open; billing deferred. Detailed risk classification, retry limits, authorization defaults and MVP scope remain undecided. Earlier pending round references are historical.

## Session 06 clarification (2026-12-27)
Earlier statements that Q-077 remains open are historical: Q-110 and Q-114 resolve the single-user budget direction (R-101/R-104), while actual enforcement, economic results and Q-079/Q-108 commercial billing remain unresolved. See [Feasibility Report](FEASIBILITY_REPORT.md) and [Technical Validation Plan](TECHNICAL_VALIDATION_PLAN.md). No provider, automation or architecture selected; session 06 subsequently approved under Q-132; technical validation remains outstanding.
