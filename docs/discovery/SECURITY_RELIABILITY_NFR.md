# Security, Reliability & Non-functional Requirements — Session 07
Status: OPEN — Discovery. Started 2026-12-27 after explicit Q-132 approval of session 06. First-round Q-133–Q-137 directions accepted. Q-136 clarified and approved (hybrid AI transfer). No implementation, chosen architecture, database design, host configuration, real account access or personal data.

## Accepted constraints carried forward
- Single-user MVP; future commercialization is deferred. Public GitHub repository contains only project documentation/synthetic examples (R-002). Local/private-cloud portability allowed; actual architecture TBD (R-063).
- R-064/R-066: archival and permanent deletion distinct, affected relationships disclosed; preserve provenance and original documents unless user deletes.
- R-067/R-068/R-084: authorization layers, specific application/content approval, approval expiry/revocation; no fabricated facts, unauthorized applications, recruiter contact, permanent deletion or private publication.
- R-070/R-071/R-095: bounded permitted recovery, transparent error/status/history; logs lifecycle unresolved.
- R-090/R-106/R-125: delegated full mailbox access with explicit consent supported, dedicated recruitment-mailbox scenario and spam/irrelevant filtering; sending separately explicitly authorized. Provider terms/privacy gate for external AI; actual processing/persistence and transfer policy pending.
- R-093/R-094/R-101/R-104/R-112/R-122: no AI extraction of job-source data; reuse unchanged analyses; PLN 50 monthly AI cap, alert at PLN 40, no paid execution without approval. Both AI routes if proven; no access or spending authorized.
- Q-127/Q-128: synthetic-first technical validation only after Discovery; real data only with approval in private environment. All integration runtime status NOT TESTED.

## Proposed risk areas for Discovery
Private access boundary and authentication; credential lifecycle; data classification/retention/deletion; trusted vs untrusted content, prompt-injection and approval boundaries; transport and storage security; mailbox and AI provider data transfer policies, privacy minimization; audit traceability and redaction; backup, restore and recovery targets; offline/provider failure, cancellation and retry safety; reliability/availability/performance/accessibility/maintainability expectations; vulnerability management and future commercial changes. Detailed NFR prioritization/quantitative metrics linked to sessions 08/09. No final technical control design.

## Round 1 — initial proposals (historical; see accepted answers below)
| ID | Topic | Proposed default | Trade-off |
|---|---|---|---|
| Q-133 | Application owner access | For truly local-only, use trusted device/OS boundary; for remote/cloud require authenticated owner-only access, strong second factor where supported; validate local exposure. | Single app sign-in everywhere provides consistent protection but creates extra login friction. Final topology TBD. |
| Q-134 | Credentials | Protect API keys/OAuth secrets in deployment-appropriate secret storage; never expose or commit them; secure persistence with revocation/rotation and access controls. | Session-only reduces persistence exposure but blocks unattended work after logout/restart. |
| Q-135 | Mail retention | Store minimal recruitment metadata, relevant excerpts and source links; retrieve full content on demand; avoid retaining unrelated data/spam. | Retaining entire relevant messages/attachments helps offline search/portability but increases sensitive data and deletion obligations. |
| Q-136 | External AI transfer | Explicit provider/purpose/data-category approval, minimized context after terms/security clearance; no credentials; sensitive mail transfer subject to validated policy. | Per-task approval gives granular control but more friction; local/manual-only protects transfer boundary at possible quality/availability cost. |
| Q-137 | Logs | Keep redacted technical metadata for configurable retention, proposed 90 days; separate durable business/authorization history subject to its own retention/deletion policy. No raw secrets/mail bodies/CVs in logs. | Shorter retention reduces sensitive record exposure but can impair diagnostics; exact duration/controls not selected. |

After first round, ask remaining authorization, data durability, failure and reliability questions; then quality/security acceptance gates. Record PO decisions with stable IDs, rationale and status. No actual safety validation or provider consent performed in Discovery.

## PO answers — round 1 checkpoint
- Q-133: application authentication irrespective of deployment location (R-126); exact authentication/session design remains open.
- Q-134: protected persistent credentials, disconnection and revocation (R-127); no implementation selected.
- Q-135: recruitment metadata, status, necessary excerpts and source links; no full-message/attachment retention by default (R-128).
- Q-137: technical diagnostic retention maximum one year (R-129); separate durable business/authorization history and deletion controls TBD.
- Q-136: provisional local/manual sensitive-data processing option, with explicit uncertainty and clarification request. Do NOT mark accepted. An external inference system processes input outside the user's local device (including ChatGPT plan usage via SIWC and the standard OpenAI API; a locally running Career OS client does not make provider inference local). Distinguish user-controlled private remote deployment from provider-managed processing. Clarify that professional experience/skills and direct identifiers/confidential content can be treated differently if explicitly approved; removing direct identifiers is not a guarantee of anonymization. Explain impact: always-local/manual restricted content can still coexist with permitted cloud tasks using minimized context under approved policy; if all professional details are restricted then cloud CV tailoring is substantially limited. No sensitive-data transmission authorized by this clarification.

## Final Q-136 answer and data classification direction
The PO explicitly chose the hybrid model and clarified that given name, surname, phone and email may be passed to external AI. This supersedes the earlier provisional local/manual-only preference; the earlier checkpoint is historical. It is not a blanket grant to every model, provider or purpose. Minimize context: omit identifiers if not needed, allow relevant career information and necessary contact details only in permitted provider/purpose/category context after provider terms and security checks. Restricted particularly sensitive content remains local/manual; credentials, passwords, access keys and tokens never sent to models. Mail data transfer remains subject to applicable provider policy and security gate; process only relevant permitted excerpts. The policy does not grant actual account access or current real-data processing. Exact category/retention rules, provider approval and test criteria to be finalized; pseudonymized content is not necessarily anonymous.

## Round 2 — Q-138–Q-142 (OPEN)
| ID | Topic | Proposed default | Trade-off |
|---|---|---|---|
| Q-138 | Owner account and authentication strength | No public registration, one owner account; strong second factor for remote access, optional locally; application sign-in always. | MFA everywhere increases protection and friction. Exact method TBD. |
| Q-139 | Storage/transport protection | Encrypt stored private data and use secure transport; protected key access, no secrets in logs; additional encryption for higher-risk data considered. | User-held/client-side encryption may restrict unattended operations, indexing, recovery. |
| Q-140 | High-risk authorization expiry | Single specific action, one use, 24-hour default expiry, immediate revocation and payload-change invalidation. | 1 hour reduces window; per-action expiry gives control with more decisions. |
| Q-141 | Disconnect vs retention | Stop future operations and revoke access; retain approved imported data/provenance unless user separately explicitly deletes after impact disclosure. | A keep/delete choice on disconnect can reduce steps but should not surprise user; deletion semantics and backups still TBD. |
| Q-142 | Untrusted content | Treat source text as data only, never authority; flag suspicious content, block affected action and require review, allow independently safe unaffected tasks. | Quarantine entire item reduces risk but can hide useful data; deterministic unaffected processing can continue with warning. |

No implementation or new round-2 decisions yet. Next rounds: data durability and failure recovery; reliability and other NFRs.
