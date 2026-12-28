# Requirements register
Statuses: PROPOSED, ACCEPTED, REJECTED, DEFERRED, OPEN. Priority proposal: Must, Should, Could, Won't (for the release under discussion); TBD until assessed. IDs remain stable. Acceptance criteria below are preliminary.
| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-001 | Governance | Repository is the authoritative project documentation; sessions are replaceable. | Must | ACCEPTED | Explicit PO constraint | New session can resume from committed state. |
| R-002 | Privacy | No personal data, actual CV, employment details or secrets in public repository. | Must | ACCEPTED | Explicit PO constraint | Committed content contains only project information and synthetic examples. |
| R-003 | Business | No application submission without explicit user approval. | Must | ACCEPTED | Explicit PO constraint | Unapproved submission is prevented. |
| R-004 | AI | Never fabricate experience or skills. | Must | ACCEPTED | Explicit PO constraint | Unsupported claims are excluded or flagged. |
| R-005 | Data | Claims should reference verified evidence. | TBD | PROPOSED | Existing README; support accuracy | TBD |
| R-006 | Data | Preserve master CV during tailoring; version application documents separately. | TBD | PROPOSED | Existing README; avoid destructive edits | TBD |
| R-007 | Functional | Verify opportunity availability before recommending. | TBD | PROPOSED | Existing README; reduce stale results | TBD |
| R-008 | NFR | Support AI portability, persistent state, modularity, auditability and reproducibility. | TBD | PROPOSED | Initial design principles; needs decomposition | TBD |
| R-009 | Automation | Minimize repetitive manual work while preserving human control. | TBD | PROPOSED | Initial design principle | TBD |
| R-010 | Functional | MVP supports retention of career knowledge between active job searches. | TBD | ACCEPTED | PO answer Q-003 | Knowledge remains retrievable across search periods; detailed lifecycle TBD. |
| R-011 | Scope | MVP serves one user. | Must | ACCEPTED | PO answer Q-004 | Core workflows work for a single user; multi-user functionality not required. |
| R-012 | NFR | Product behavior should be configurable rather than hardcoded to a particular person. | TBD | PROPOSED | Future commercial intent | TBD |
| R-013 | Business | Support hard constraints, soft preferences and flexible preferences in opportunity evaluation. | TBD | ACCEPTED | PO Q-012; balance speed and quality | Noncompliant known hard constraints exclude offers; soft mismatches lower fit; flexible exceptions have rationale. Unknown values TBD. |
| R-014 | Usability | Target daily recommendation review of 5–10 minutes and weekly recruitment management of at most 30 minutes. | TBD | ACCEPTED | PO Q-011; reduce effort | Measure representative workflows separately from interviews and tasks; protocol TBD. |
Further requirements, dependencies, risks, edge cases and measurable criteria to be elicited.

## Accepted workflow requirements (priority pending)
| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-015 | Functional | Support multiple search Career Missions with at most one active in MVP. | TBD | ACCEPTED | PO Q-014 | Detailed criteria TBD; verify feasibility where applicable. |
| R-016 | Functional | Hybrid scheduled and on-demand opportunity discovery, subject to feasibility. | TBD | ACCEPTED | PO Q-015 | Detailed criteria TBD; verify feasibility where applicable. |
| R-017 | Functional | Central inbox, daily digest and optional high-fit alerts. | TBD | ACCEPTED | PO Q-016 | Detailed criteria TBD; verify feasibility where applicable. |
| R-018 | Functional | Prepare application documents only after user expresses interest in MVP. | TBD | ACCEPTED | PO Q-017 | Detailed criteria TBD; verify feasibility where applicable. |
| R-019 | Functional | Hybrid assisted and manual recruitment tracking, subject to integration feasibility. | TBD | ACCEPTED | PO Q-018 | Detailed criteria TBD; verify feasibility where applicable. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-020 | Functional | Reuse previous Career Mission settings with a brief freshness review. | TBD | ACCEPTED | PO Q-019 | Detailed criteria TBD. |
| R-021 | Functional | Show opportunities with unknown mandatory criteria with a warning; unknown is not a confirmed mismatch. | TBD | ACCEPTED | PO Q-020 | Detailed criteria TBD. |
| R-022 | Functional | Archive rejected opportunities and allow optional rejection reasons to improve recommendations. | TBD | ACCEPTED | PO Q-021 | Detailed criteria TBD. |
| R-023 | Functional | Separate document approval from explicit submission authorization. | TBD | ACCEPTED | PO Q-022 | Detailed criteria TBD. |
| R-024 | Functional | Support Career Mission start, pause, resume and completion. | TBD | ACCEPTED | PO Q-023 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-025 | Functional | Merge duplicate listings into one opportunity, retain links to all source listings in opportunity details, and prefer the employer website. | TBD | ACCEPTED | PO Q-024 | Detailed criteria TBD. |
| R-026 | Functional | Mark expired saved opportunities inactive, retain history and notify the user. | TBD | ACCEPTED | PO Q-025 | Detailed criteria TBD. |
| R-027 | Functional | Ask a short question about missing evidence and retain confirmed information for reuse; never fabricate claims. | TBD | ACCEPTED | PO Q-026 | Detailed criteria TBD. |
| R-028 | Functional | Stop new opportunity discovery when search is paused or completed while continuing to track ongoing recruitment processes. | TBD | ACCEPTED | PO Q-027 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-029 | Functional | Use Career Mission as the official term replacing Campaign. | TBD | ACCEPTED | PO Q-029 | Detailed criteria TBD. |
| R-030 | Functional | Separate inbox, saved, rejected and active recruitment views. | TBD | ACCEPTED | PO Q-030 | Detailed criteria TBD. |
| R-031 | Functional | Prefer employer source while displaying conflicting information and its sources. | TBD | ACCEPTED | PO Q-031 | Detailed criteria TBD. |
| R-032 | Functional | Show previously encountered opportunities again; recurrence cadence remains open. | TBD | ACCEPTED | PO Q-032 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-033 | Functional | Opportunity details include full listing information, sources, requirements and fit analysis. | TBD | ACCEPTED | PO Q-034 | Detailed criteria TBD. |
| R-034 | Functional | Provide a percentage fit score, rationale, strengths and competency gaps; not a hiring probability. | TBD | ACCEPTED | PO Q-035 | Detailed criteria TBD. |
| R-035 | Functional | Prepare tailored CVs, cover letters, recruiter messages and application form answers. | TBD | ACCEPTED | PO Q-036 | Detailed criteria TBD. |
| R-036 | Functional | Support detailed recruitment statuses: preparation, approval, submitted, screening, interviews, task, offer, rejection, withdrawal and hired. | TBD | ACCEPTED | PO Q-037 | Detailed criteria TBD. |
| R-037 | Functional | Repeat recommendations after a defined interval or material listing change; interval TBD. | TBD | ACCEPTED | PO Q-038 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-038 | Functional | Support standard and user-defined Career Mission criteria. | TBD | ACCEPTED | PO Q-039 | Detailed criteria TBD. |
| R-039 | Functional | Discover opportunities across job boards, LinkedIn, employer websites, specialist portals, public institutions and user-defined sources, subject to feasibility. | TBD | ACCEPTED | PO Q-040 | Detailed criteria TBD. |
| R-040 | Functional | Support manual opportunity import from URL, text, file or screenshot. | TBD | ACCEPTED | PO Q-041 | Detailed criteria TBD. |
| R-041 | Functional | Maintain one tailored CV per opportunity; preserve master CV independently. Editing and revision semantics remain open. | TBD | ACCEPTED | PO Q-042 | Detailed criteria TBD. |
| R-042 | Functional | Provide deadline reminders; automated follow-up drafting is not selected by Q-043. | TBD | ACCEPTED | PO Q-043 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-043 | Functional | Interview Coach: listing-based questions and learning materials deferred beyond first MVP; placeholder only in first MVP. | Won't (functional capability, first MVP) | DEFERRED | PO Q-044 | Detailed criteria TBD. |
| R-044 | Functional | Recruitment Tasks: storage of task content and deadline deferred beyond first MVP. | Won't (functional capability, first MVP) | DEFERRED | PO Q-045 | Detailed criteria TBD. |
| R-045 | Functional | Company Intelligence: basic company information capability deferred beyond first MVP. | Won't (functional capability, first MVP) | DEFERRED | PO Q-046 | Detailed criteria TBD. |
| R-046 | Functional | Career Analytics: funnel, response rates, response times, source and document effectiveness, trends and improvement recommendations. | TBD | ACCEPTED | PO Q-047 | Detailed criteria TBD. |
| R-047 | Functional | Orchestrator: dashboard, state-aware conversational assistant and proactive suggestions for approval. | TBD | ACCEPTED | PO Q-048 | Detailed criteria TBD. |
| R-048 | Functional | First MVP includes an Interview Coach placeholder without functional interview preparation. | TBD | ACCEPTED | PO Q-044 clarification | Placeholder does not imply working interview preparation. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-049 | Functional | Career Strategy deferred beyond first MVP. | Won't (first MVP) | DEFERRED | PO Q-049 | Detailed criteria TBD. |
| R-050 | Functional | Salary Research and Negotiation Coach deferred beyond first MVP. | Won't (first MVP) | DEFERRED | PO Q-050 | Detailed criteria TBD. |
| R-051 | Functional | Standalone Skill Gap Analysis and Portfolio Management deferred beyond first MVP; opportunity-specific competency gap analysis remains accepted. | Won't (first MVP) | DEFERRED | PO Q-051 | Detailed criteria TBD. |
| R-052 | Functional | Allow manual and AI-directed edits to one current tailored CV per opportunity. | TBD | ACCEPTED | PO Q-052 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-053 | Functional | Career Memory retains experience, education, skills, projects, responsibilities, achievements, certificates, evidence, goals, preferences, recruitment history, feedback and career decisions. | TBD | ACCEPTED | PO Q-054 | Detailed criteria TBD. |
| R-054 | Functional | Support import of CVs, documents, professional profiles and other materials plus AI-assisted elicitation. | TBD | ACCEPTED | PO Q-055 | Detailed criteria TBD. |
| R-055 | Functional | Distinguish user-confirmed, documented, inferred and outdated information; retain provenance. These attributes may overlap; detailed semantics remain open. | TBD | ACCEPTED | PO Q-056 | Detailed criteria TBD. |
| R-056 | Functional | Automatically retain newly discovered information as unconfirmed; require approval before use in CVs. | TBD | ACCEPTED | PO Q-057 | Detailed criteria TBD. |
| R-057 | Functional | Career Memory is the authoritative career knowledge source; master CV is a separate derived document. | TBD | ACCEPTED | PO Q-058 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-058 | Functional | Preserve conflicting career facts, flag conflicts and request user resolution. | TBD | ACCEPTED | PO Q-059 | Detailed criteria TBD. |
| R-059 | Functional | Archive superseded information and retain change history. | TBD | ACCEPTED | PO Q-060 | Detailed criteria TBD. |
| R-060 | Functional | Provide a Knowledge Inbox and approval directly within AI conversations. | TBD | ACCEPTED | PO Q-061 | Detailed criteria TBD. |
| R-061 | Functional | Support complete export and import of knowledge, documents, settings, recruitment history and relationships. | TBD | ACCEPTED | PO Q-062 | Detailed criteria TBD. |
| R-062 | Functional | Retain an immutable copy of the actually submitted CV alongside one current working document. | TBD | ACCEPTED | PO Q-063 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-063 | Non-functional | Permit local and private cloud storage without vendor lock-in; public repository remains free of personal data. | TBD | ACCEPTED | PO Q-064 | Detailed criteria TBD. |
| R-064 | Functional | Support archival or permanent deletion with disclosure of affected relationships and consequences. | TBD | ACCEPTED | PO Q-065 | Detailed criteria TBD. |
| R-065 | Functional | Present potential fit separately without increasing confirmed Match Score. | TBD | ACCEPTED | PO Q-066 | Detailed criteria TBD. |
| R-066 | Functional | Retain source documents and provenance relationships while allowing user deletion of originals. | TBD | ACCEPTED | PO Q-067 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-067 | Functional | Adopt L1 autonomous discovery, availability checks, fit analysis, deduplication and reminders; L2 human approval of prepared documents, new confirmed facts and goal/preference changes; L3 explicit authorization for submission, recruiter contact and permanent deletion; L4 prohibit fabrication, unauthorized applications and publication of private data. Existing interest gate for document preparation remains binding. | TBD | ACCEPTED | PO Q-069 | Detailed criteria TBD. |
| R-068 | Functional | Submission authorization applies only to the specific application and approved content; material changes require renewed authorization. | TBD | ACCEPTED | PO Q-070 | Detailed criteria TBD. |
| R-069 | Non-functional | Support switching AI providers and selecting different models for different tasks without loss of knowledge or configuration. | TBD | ACCEPTED | PO Q-071 | Detailed criteria TBD. |
| R-070 | Non-functional | Use bounded recovery attempts and alternative methods within existing permissions; report unresolved problems and possible actions. | TBD | ACCEPTED | PO Q-072 | Detailed criteria TBD. |
| R-071 | Functional | Expose activity history, statuses, errors, sources, costs, decision rationales and approvals. Cost availability and log retention remain open. | TBD | ACCEPTED | PO Q-073 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-072 | Functional | Configurable discovery frequency per source plus on-demand discovery. | TBD | ACCEPTED | PO Q-074 | Detailed criteria TBD. |
| R-073 | Functional | Orchestrator delegates tasks to specialized agents. | TBD | ACCEPTED | PO Q-075 | Detailed criteria TBD. |
| R-074 | Non-functional | Persist progress and resume automatically when safe; otherwise request user decision. | TBD | ACCEPTED | PO Q-076 | Detailed criteria TBD. |
| R-075 | Functional | Monthly and task budgets, warnings and approval before exceeding budget selected provisionally; PO requests further cost and commercialization analysis due to recurring credit purchase friction. API economics and billing model remain open. | TBD | PROPOSED | PO Q-077 | Detailed criteria TBD. |
| R-076 | Non-functional | Retrieve relevant knowledge and task state from persistent sources; pass only necessary context. | TBD | ACCEPTED | PO Q-078 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-077 | Non-functional | Minimize unnecessary AI calls; use deterministic mechanisms where appropriate. | TBD | ACCEPTED | PO Q-080 | Detailed criteria TBD. |
| R-078 | Functional | Provide global and individual automation controls and configurable notifications. | TBD | ACCEPTED | PO Q-082 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-079 | Functional | Validate agent outputs with automated rules and additional AI review for high-risk tasks; existing human approvals remain mandatory. | TBD | ACCEPTED | PO Q-084 | Detailed criteria TBD. |
| R-080 | Functional | Propose persistent behavioral rules from user corrections; require user approval before applying them. | TBD | ACCEPTED | PO Q-085 | Detailed criteria TBD. |
| R-081 | Functional | Allow configurable agent instructions with change history and protection of higher-level safety rules. | TBD | ACCEPTED | PO Q-086 | Detailed criteria TBD. |
| R-082 | Functional | Verify ambiguous external action outcomes before retrying; stop and request user decision if uncertainty persists. | TBD | ACCEPTED | PO Q-087 | Detailed criteria TBD. |
| R-083 | Functional | Provide AI Task Center with task list, progress, queue, dependencies, errors, pause, cancellation and resume controls. | TBD | ACCEPTED | PO Q-088 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-084 | Functional | Support configurable authorization expiry and revocation before execution. | TBD | ACCEPTED | PO Q-089 | Detailed criteria TBD. |
| R-085 | Functional | Orchestrator prioritizes tasks and accounts for dependencies; user can manually reorder tasks. | TBD | ACCEPTED | PO Q-090 | Detailed criteria TBD. |
| R-086 | Functional | Expose results, concise rationales, sources, assumptions and uncertainty. | TBD | ACCEPTED | PO Q-091 | Detailed criteria TBD. |
| R-087 | Functional | Provide side-effect-free agent configuration testing, result comparison and rollback. | TBD | ACCEPTED | PO Q-092 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-088 | Functional | Support Polish and international job sources with configurable target markets. | TBD | ACCEPTED | PO Q-094 | Detailed criteria TBD. |
| R-089 | Functional | Use permitted automated access methods and manual import fallback; minimize unnecessary token consumption, including for sources without APIs. | TBD | ACCEPTED | PO Q-095 | Detailed criteria TBD. |
| R-090 | Functional | Read recruitment messages, propose status updates, prepare replies and send only with explicit authorization. | TBD | ACCEPTED | PO Q-096 | Detailed criteria TBD. |
| R-091 | Functional | Support PDF, DOCX, Markdown, plain text, image import and structured data exchange formats; detailed import/export matrix remains open. | TBD | ACCEPTED | PO Q-097 | Detailed criteria TBD. |
| R-092 | Functional | Provide central integration management with permission scope, connection status, testing and disconnection. | TBD | ACCEPTED | PO Q-098 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-093 | Functional | Do not use AI for job-source extraction, including fallback; report parser failure. | Must | ACCEPTED | PO Q-099 | Detailed criteria TBD. |
| R-094 | Functional | Reuse analysis results and reanalyze only after material changes to listing, career knowledge or matching criteria. | TBD | ACCEPTED | PO Q-100 | Detailed criteria TBD. |
| R-095 | Functional | Use bounded permitted recovery attempts, expose integration status and propose alternatives. | TBD | ACCEPTED | PO Q-101 | Detailed criteria TBD. |
| R-096 | Functional | Provide internal calendar and optional external calendar integrations; external event creation requires approval. | TBD | ACCEPTED | PO Q-102 | Detailed criteria TBD. |
| R-097 | Constraint | Before MVP inclusion, verify integration access, terms, costs, data quality, stability, limits and alternatives. | TBD | ACCEPTED | PO Q-103 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-98 | Non-functional | Measure total cost including models, infrastructure, storage, maintenance, licensing and cost per active user. | TBD | ACCEPTED | PO Q-105 | Detailed criteria TBD. |
| R-99 | Non-functional | Choose the least expensive model meeting task quality requirements. | TBD | ACCEPTED | PO Q-106 | Detailed criteria TBD. |
| R-100 | Non-functional | Keep non-AI functions available during AI unavailability; allow deferral or manual completion. | TBD | ACCEPTED | PO Q-107 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-101 | Constraint | Set single-user MVP AI experiment monthly spending ceiling to PLN 50, excluding other infrastructure. | TBD | ACCEPTED | PO Q-110 | Detailed criteria TBD. |
| R-102 | Functional | Measure usage, cost, model, task type, duration, cache, retries and result quality; distinguish unavailable metrics from zero. | TBD | ACCEPTED | PO Q-111 | Detailed criteria TBD. |
| R-103 | Constraint | All integrations are optional; available capabilities depend on connected services. | TBD | ACCEPTED | PO Q-113 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-104 | Functional | Warn at 80% of AI budget; estimate costs before execution and block tasks predicted to exceed the limit; allow explicit manual budget increases. | TBD | ACCEPTED | PO Q-114 | Detailed criteria TBD. |
| R-105 | Constraint | Prioritize Polish IT job boards, LinkedIn, employer websites and public institutions for feasibility research. | TBD | ACCEPTED | PO Q-115 | Detailed criteria TBD. |
| R-106 | Functional | Allow full mailbox access with explicit consent; processing scope and privacy safeguards require separate approval. | TBD | ACCEPTED | PO Q-116 | Detailed criteria TBD. |
| R-107 | Functional | For unsupported submission integrations, prepare materials, redirect to form, provide copyable answers and allow user confirmation of submission. | TBD | ACCEPTED | PO Q-117 | Detailed criteria TBD. |
| R-108 | Functional | Maintain an integration registry with feasibility status, access methods, restrictions, costs, evidence, verification date and alternatives. | TBD | ACCEPTED | PO Q-118 | Detailed criteria TBD. |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-109 | Constraint | Prefer direct permitted portal integrations | TBD | ACCEPTED | Q-119 | Feasibility gates apply |
| R-110 | Constraint | Technical validation before final MVP inclusion | Must | ACCEPTED | Q-120 | Successful authorized test documented |

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-111 | Functional | Support non-AI operation and eventually alternative providers or local models if Free inference is unavailable. | TBD | ACCEPTED | Q-122 | Detailed criteria TBD |
| R-112 | Functional | On allowance exhaustion offer wait, manual completion or alternative model; paid execution requires prior approval. | TBD | ACCEPTED | Q-123 | Detailed criteria TBD |
| R-113 | Functional | Retain manual import and consider permitted alternatives including aggregators when direct integration fails. | TBD | ACCEPTED | Q-126 | Detailed criteria TBD |
| R-114 | Constraint | Use synthetic data first; controlled real-data tests only in private environment. | TBD | ACCEPTED | Q-127 | Detailed criteria TBD |

## Session 06 validation obligations (accepted direction, detailed criteria to be finalized)
| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-115 | Constraint | Evaluate sanctioned Sign in with ChatGPT first; standard OpenAI API key also available for deliberate cost evaluation if independently validated, always with required paid approval (R-122). | TBD | ACCEPTED | Q-109/Q-123 | Identity, granted inference scope and completed request tested separately; no unauthorized access/paid fallback. |
| R-116 | Non-functional | Review single-user AI costs after 30 active usage days with weekly reviews. | TBD | ACCEPTED | Q-112 | Weekly and final reports with measured versus unknown costs; operational pilot after implementation, protocol validated earlier. |
| R-117 | Constraint | Evaluate both local and cloud eligibility/cost before selecting architecture; validate ChatGPT Free, Plus, standard API and one alternative model. | TBD | ACCEPTED | Q-124/Q-125 | Same agreed benchmark and eligibility evidence across variants; record unavailable cases. |
| R-118 | Constraint | Separate desk research in Discovery from authorized technical validation before implementation. | Must | ACCEPTED | Q-128/R-110 | No live tests during Discovery; results and approval gates before integration inclusion. |
| R-119 | Constraint | Record reproducible test scenario, expected and actual result, cost, performance, limitations and evidence. | TBD | ACCEPTED | Q-129 | Each test uses evidence template and records NOT TESTED when no result. |
| R-120 | Constraint | Evaluate failed integration impact; seek PO decision to substitute, reduce scope or block implementation if essential. | TBD | ACCEPTED | Q-130 | Failure decision and alternative recorded; hard access/safety gates remain. |
| R-121 | Non-functional | Compare alternative model by low total cost, adequate task quality, favorable license and low vendor dependency. | TBD | ACCEPTED | Q-131 | Benchmark quality, cost, artifacts/license and portability; exact thresholds TBD. |

Historical note: R-075 is the previous provisional budget direction; R-101 and R-104 now define the accepted single-user cost control policy. Enforcement feasibility and customer billing remain unresolved; do not treat historical PROPOSED status as overturning accepted policy. R-98 and R-99 retain their existing IDs. Q-096/R-090 incoming reply drafting does not approve proactive automated follow-ups excluded under R-042.

## PO discussion refinements (Q-132 discussion)
| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-122 | Functional | Provide both independently validated SIWC and standard API integrations if feasible; measure actual API usage/cost during the 30-active-day MVP experiment even when SIWC is available. | TBD | ACCEPTED | PO Q-132 discussion, Q-109/Q-112/Q-123 | Each connection independently validated, separate telemetry, intentional paid selection/approval and existing PLN 50 monthly AI guard. No paid task implicitly approved. |
| R-123 | Non-functional | Assess combined market coverage of all permitted opportunity sources rather than only individual integrations. | TBD | ACCEPTED | PO Q-132 discussion | Coverage against defined lawful reference sample, uniqueness/overlap/freshness; quantitative target TBD sessions 08/09. |
| R-124 | Non-functional | Select task-appropriate AI model by adequate quality and cost; use deterministic extraction and appropriate filtering before semantic analysis. | TBD | ACCEPTED | PO Q-132 discussion, Q-099/Q-106 | Quality/cost benchmark per task type; no AI extraction, unauthorized paid escalation or fabricated facts. |
| R-125 | Functional | Support dedicated recruitment-mailbox configuration for single-user MVP, excluding spam and irrelevant material from downstream recruitment processing, with consent and separate send authorization. | TBD | ACCEPTED | PO Q-132 discussion; Q-096/Q-116 | Dedicated account configuration, explicit permission, filtering/privacy tests and explicit send consent; provider/security review still required, no account chosen. |

## Session 07 first-round accepted security directions
| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-126 | Security | Require application authentication regardless of local/private-cloud deployment. | TBD | ACCEPTED | PO Q-133 | Access denied to unauthenticated owner-session attempts; detailed auth/session/second-factor criteria TBD. |
| R-127 | Security | Securely persist integration credentials, support disconnection and revocation, never store secrets in public repositories/logs or expose to unauthorized clients. | TBD | ACCEPTED | PO Q-134 | Protected storage and successful revocation tests; exact mechanism deferred. |
| R-128 | Privacy | Retain recruitment mailbox metadata, status, necessary excerpts and links to original messages by default; exclude full-message/attachment archival and irrelevant content by default. | TBD | ACCEPTED | PO Q-135/R-125 | Synthetic mailbox retention and exclusion tests; deletion and excerpt policy TBD. |
| R-129 | Non-functional | Limit technical diagnostic log retention to a maximum of one year; separate recruitment and authorization history lifecycle, redact content and secrets. | TBD | ACCEPTED | PO Q-137/R-071 | No technical log retained past one year under approved policy; shorter default, deletion/backup details TBD. |

Q-136 clarified and approved; provisional local-only option superseded.

| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-130 | Privacy | Classify data and minimize AI context in a hybrid processing policy. Permit necessary career context and contact details (given name, surname, phone, email) to approved external models under permitted purposes/provider and security gates; restrict particularly sensitive content to approved local/manual processing and prohibit secrets in prompts. | TBD | ACCEPTED | Final PO Q-136 | Test category-based allow/deny decisions, minimized payload and mailbox policy; no unnecessary identifiers, secret disclosure or unrestricted transfer. Exact category definitions and retention/provider eligibility TBD. |

## Round 2 accepted security directions
| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-131 | Security | Require single owner account and mandatory second-factor authentication in every deployment; no public registration for MVP. | TBD | ACCEPTED | PO Q-138/R-126 | Verify unauthorized and second-factor-bypass attempts fail in local and remote modes; method/recovery TBD. |
| R-132 | Security | Encrypt stored private data and communications. | TBD | ACCEPTED | PO Q-139 | Encrypted storage/transport, key protection and restore test; exact mechanisms TBD. |
| R-133 | Security | Default one-time high-risk action authorization validity to 24 hours; invalidate at use, revocation or material change. | TBD | ACCEPTED | PO Q-140/R-068/R-084 | Synthetic tests before and after expiry, payload changes, double execution, revocation; no unapproved side effects. |
| R-134 | Privacy | At integration disconnection revoke access and provide explicit keep/delete choice for imported data, with deletion impact disclosure and confirmation. | TBD | ACCEPTED | PO Q-141/R-064/R-092 | Test disconnect, stop pending jobs, revocation, both user choices, affected relationships and retention disclosures. |
| R-135 | Security | Treat external materials as untrusted content; flag suspected manipulation, block affected action and ask user for verification. External content cannot acquire privileges or override constraints. | TBD | ACCEPTED | PO Q-142/R-067 | Malicious synthetic content never triggers external action; affected action stopped and visible; no automatic harmful retry. |

## Round 3 accepted durability/recovery directions
| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-136 | Reliability | Create encrypted daily, on-demand and pre-risky-migration backups in private storage; verify restore. | TBD | ACCEPTED | PO Q-143/R-132 | Synthetic backup and restore, backup schedule evidence, fail-visible operation; mechanism TBD. |
| R-137 | Privacy | Limit routine rolling backup retention to 30 days and disclose residual copies on deletion; prevent deleted data silently reappearing on restore. | TBD | ACCEPTED | PO Q-144/R-134 | Retention and deletion/restore lifecycle exercises; no copies retained beyond policy without explicit separate basis. |
| R-138 | Reliability | Achieve RPO of at most 5 minutes of recorded changes lost after major failure. | TBD | ACCEPTED | PO Q-145 | Controlled destructive synthetic recovery exercise with timestamps and recovered record verification; daily snapshot alone insufficient; cost and feasibility gate. |
| R-139 | Reliability | Achieve RTO of at most 1 hour to restore core application access and data after major failure, excluding independent provider recovery time. | TBD | ACCEPTED | PO Q-146 | Measured synthetic disaster recovery elapsed time, healthy authenticated access and consistent data; no claim until measured. |
| R-140 | Reliability | Permit at most two retries after initial failed attempt for safe permitted transient operations. Respect provider limits, backoff, remaining budget/approval and verification of ambiguous side effects. | TBD | ACCEPTED | PO Q-147/R-070/R-082/R-095 | Simulated transient failures: no more than three total attempts, no unauthorized charge/side effect, stop and report failure. |

## Round 4 accepted non-functional directions
| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-141 | Reliability | Observe and report core availability/interruption without fixed uptime-percentage target in MVP; distinguish external provider and intended local-device downtime. | TBD | ACCEPTED | PO Q-148 | Availability reporting and incident measurements; no numerical uptime SLA inferred; RPO/RTO remain applicable. |
| R-142 | Performance | Target p95 <= 1 second for ordinary interactive core operations under representative conditions; exclude asynchronous AI/external fetch/bulk import and report separate latency. | TBD | ACCEPTED | PO Q-149 | Measured agreed sample/workload/environment; asynchronous work exposes progress; benchmark definition TBD session 09. |
| R-143 | Reliability | Support basic locally available manual/core functionality with unavailable internet or external services; no mandatory full offline cloud synchronization. | TBD | ACCEPTED | PO Q-150/R-100 | Local synthetic offline test retains permitted read/edit/manual use; unavailable actions disabled/deferred; no false external success. |
| R-144 | Accessibility | Target WCAG 2.2 AA for all scoped MVP UI. | TBD | ACCEPTED | PO Q-151 | Automated and manual accessibility checks of scoped flows and documented issues; no conformance claim until demonstrated. |
| R-145 | Quality | Gate releases on automated core workflow, security and data-integrity tests and a backup/rollback plan for risky migrations. | TBD | ACCEPTED | PO Q-152/R-136 | Required checks pass, migration backup and rollback/recovery evidence recorded; no deployment policy or automation configuration selected. |

## Round 5 accepted operational security and maintainability directions
| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-146 | Security | Default interactive session inactivity lock after 30 minutes, authenticated unlock and mandatory 2FA policy; no implicit grant extension. | TBD | ACCEPTED | PO Q-153/R-131 | Synthetic inactivity boundary, unauthorized unlock and session/task authorization separation tests; implementation TBD. |
| R-147 | Security | Stop affected functions/integrations and alert owner during suspected security incident; suspend all external and AI operations for serious/systemic or uncertain-scope threats until reviewed recovery. | TBD | ACCEPTED | PO Q-154/R-135 | Simulated local vs systemic threats, global AI/external action block, safe local access where feasible, explicit review and recovery evidence. |
| R-148 | Operability | Private status dashboard and notifications for faults, security, backup and cost events, retaining privacy and redaction. | TBD | ACCEPTED | PO Q-155/R-071/R-092/R-104/R-129 | Simulated incidents visible in status and alerts; no unapproved telemetry or private content leak; delivery/severity details TBD. |
| R-149 | UX | Responsive desktop/mobile UI for scoped core workflows including review and approval. | TBD | ACCEPTED | PO Q-156/R-144 | Agreed desktop/mobile viewport and interaction tests for scoped flows; browser/device matrix TBD. |
| R-150 | Security | Automated dependency/vulnerability checks before deployment and weekly security review; unresolved critical security findings block release. | TBD | ACCEPTED | PO Q-157/R-145 | Review/check evidence, critical finding simulated release block; remediation targets and tools TBD. |

Q-133–Q-157 directions and session-level Q-158 approved on 2026-12-28. No final MVP priorities approved yet. Detailed prioritization and quality thresholds remain in sessions 08/09. No final MVP scope or architecture implied by accepted directions.

## Session 08 round 1 scope decisions
| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-151 | Scope | Deliver complete assisted job-search workflow from career knowledge and opportunity discovery through truthful application materials, authorized submission or manual handoff and recruitment tracking. | TBD | ACCEPTED | PO Q-159 | End-to-end synthetic workflow and outcome/history; explicit exclusions and gates maintained. |
| R-152 | Scope | First MVP requires meaningful lawful validated automated market coverage; manual import remains fallback, not a substitute for this viability gate. | TBD | ACCEPTED | PO Q-160/R-123 | Reference sample and target approved session 09; evidence across permitted sources; unmet gate escalated to PO. |
| R-153 | Scope | Include structured editable Career Memory, evidence/provenance, document import and AI-assisted information acquisition where permitted/validated, independent master CV and approval of new facts before CV use. | TBD | ACCEPTED | PO Q-161 | Synthetic import/edit/approval and evidence-based reuse; export/restore and privacy obligations retained. |
| R-154 | Scope | Include tailored CV and copyable form answers plus optional on-demand cover letters and recruiter replies. | TBD | ACCEPTED | PO Q-162 | Verified materials, editable/reviewable, explicit separate authorization for send/submission; manual handoff, no fabrication/proactive follow-up. |
| R-155 | Scope | Include dashboard, contextual AI chat, AI Task Center, activity history and authorization management. | TBD | ACCEPTED | PO Q-163 | State-aware and permission-bound workflow, task states, human approval and visible cost/errors/history; AI outage retains manual alternatives. |

## Session 08 round 2 scope decisions
| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-156 | Scope | Include full configured Career Mission/Job Radar discovery, verification, deduplication, fit, inbox, daily digest and optional high-fit alerts. | TBD | ACCEPTED | PO Q-164/R-152 | One active mission, retained configs, lawful source and synthetic end-to-end/notifications; coverage gate mandatory. |
| R-157 | Scope | Include detailed recruitment stages/status history, deadlines/reminders, immutable submitted CV and proposed status updates from validated integrations with manual fallback. | TBD | ACCEPTED | PO Q-165 | Synthetic timeline, snapshot, reminder and proposed/manual status update workflow; no unauthorized changes or deferred features. |
| R-158 | Scope | Include conditional optional mailbox read, proposed updates, reply preparation and send after separate explicit approval if validated. | TBD | ACCEPTED | PO Q-166/R-090/R-125/R-128/R-130 | Provider permission/security/validation, exact authorized send, fallback copyable replies/manual tracking; no actual connection prerequisite. |
| R-159 | Scope | Include internal recruitment calendar/reminders; optional independently validated external integrations with event-write approval. | TBD | ACCEPTED | PO Q-167/R-096 | Internal event flow works standalone; optional external validated, no unapproved write/invitation. |
| R-160 | Scope | Include Career Analytics funnel, response rate/time, source/document effectiveness and costs from actual available evidence. | TBD | ACCEPTED | PO Q-168 | Correct synthetic metrics, sample limitations and unknown cost shown, no misleading attribution; thresholds TBD. |

## Session 08 round 3 scope decisions
| ID | Type | Requirement | Priority | Status | Rationale | Acceptance |
|---|---|---|---|---|---|---|
| R-161 | Scope | Include editable document content, configurable templates, preview and PDF/DOCX export, independent master and immutable submitted snapshot. | TBD | ACCEPTED | PO Q-169 | Synthetic editable/rendered outputs meet agreed fidelity and evidence checks; full drag-and-drop layout editor not selected. |
| R-162 | Scope | Include both authorized SIWC and standard API if independently validated; test one independent alternative and expose optionally if feasible and adequate. | TBD | ACCEPTED | PO Q-170/R-122 | Independent authorization, quality/cost, availability and budget tests; no silent paid fallback. Alternative benchmark required; production exposure optional. |
| R-163 | Scope | Include agent instruction/model/automation/budget settings, history, side-effect-free configuration testing, rollback and immutable security/authorization boundaries. | TBD | ACCEPTED | PO Q-171 | Synthetic configuration/version/rollback test, safe preview and rejection of unsafe override, no paid execution without approval. |
| R-164 | Scope | Provide in-app alerts/reminders/digests and optional validated external owner-notification channels with consent and privacy. | TBD | ACCEPTED | PO Q-172 | In-app notifications available; external channels independently validated, explicitly enabled and minimized. |
| R-165 | Scope constraint | Exclude multi-user/public commercial onboarding and customer billing, native apps, full offline cloud sync, proactive ongoing career monitoring, unsupported auto-submission, agent marketplace and prior expressly deferred capabilities from first MVP. | Won't (excluded capabilities; enforcement mandatory) | ACCEPTED | PO Q-173 | Scope review excludes named items; no unauthorized action or safety regression now or later. |

Session 08 priority proposal: see [MVP Priority Matrix](MVP_PRIORITY_MATRIX.md), covering all 165 stable requirement IDs. Existing approved priorities and statuses remain unchanged until Q-174 explicit approval; historical proposed or superseded requirements are annotated in the matrix without being silently accepted. 
