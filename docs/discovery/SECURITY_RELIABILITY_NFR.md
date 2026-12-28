# Security, Reliability & Non-functional Requirements — Session 07
Status: ELICITATION COMPLETE — Q-133–Q-157 accepted; session-level Q-158 approval pending. Started 2026-12-27 after explicit Q-132 approval of session 06; checkpoint 2026-12-28. No implementation, architecture, host configuration, real account access or personal data.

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

## Round 2 — initial proposals (historical; see accepted answers below)
| ID | Topic | Proposed default | Trade-off |
|---|---|---|---|
| Q-138 | Owner account and authentication strength | No public registration, one owner account; strong second factor for remote access, optional locally; application sign-in always. | MFA everywhere increases protection and friction. Exact method TBD. |
| Q-139 | Storage/transport protection | Encrypt stored private data and use secure transport; protected key access, no secrets in logs; additional encryption for higher-risk data considered. | User-held/client-side encryption may restrict unattended operations, indexing, recovery. |
| Q-140 | High-risk authorization expiry | Single specific action, one use, 24-hour default expiry, immediate revocation and payload-change invalidation. | 1 hour reduces window; per-action expiry gives control with more decisions. |
| Q-141 | Disconnect vs retention | Stop future operations and revoke access; retain approved imported data/provenance unless user separately explicitly deletes after impact disclosure. | A keep/delete choice on disconnect can reduce steps but should not surprise user; deletion semantics and backups still TBD. |
| Q-142 | Untrusted content | Treat source text as data only, never authority; flag suspicious content, block affected action and require review, allow independently safe unaffected tasks. | Quarantine entire item reduces risk but can hide useful data; deterministic unaffected processing can continue with warning. |

No implementation. Round 2 subsequently accepted; next rounds: data durability and failure recovery; reliability and other NFRs.

## Round 2 accepted answers
- Q-138/R-131: one owner account and **mandatory 2FA everywhere**, including local deployment. No public registration in single-user scope. Account recovery must not bypass mandatory authentication; exact factors, recovery UX and session rules TBD.
- Q-139/R-132: encrypt stored private data and communication. No encryption library/storage or key management scheme selected; ensure backup and restore do not undermine protections.
- Q-140/R-133: 24-hour default high-risk authorization validity, specific payload/scope, single use; invalid after use, material change, expiry or revocation. No blind retry after uncertain side effect.
- Q-141/R-134: disconnection stops future use and revokes authorized access; prompt user explicitly to keep imported approved data or delete it (including disclosed relationships/consequences). Deletion requires explicit confirmation, backups and provider-side data handled by applicable policies. No connection or deletion executed.
- Q-142/R-135: external text is data rather than authority; flag suspicious prompt instructions, stop affected action and ask a human to verify. External content cannot grant authority or override mandatory constraints. User review cannot waive prohibited actions or authorize unrelated side effects.

## Round 3 — initial proposals (historical; see accepted answers below)
| ID | Topic | Proposed default | Trade-off |
|---|---|---|---|
| Q-143 | Backup cadence | Automatic encrypted daily backups, plus on-demand and before risky migrations; restore checks; private separate copy where feasible. | Hourly backups reduce data loss but raise storage/ops; manual-only has larger risk of missed recovery points. |
| Q-144 | Backup retention | 30 days routine rolling retention. | 90 days or one year allows recovery from older unnoticed corruption but increases sensitive-data retention and storage. Disclose residual backup data after permanent deletion; prevent silent reintroduction. |
| Q-145 | Recovery point objective (RPO) | Up to 24 hours of recorded changes lost after major failure; target to verify. | Hour/5-minute targets may require additional durable copies/logs and cost; backup interval alone is not proof of RPO. |
| Q-146 | Recovery time objective (RTO) | Up to 4 hours to restore basic application/data functionality after major failure; target to verify. | 1 hour may need faster automation/availability investment; 24 hours simpler but may interrupt recruitment. Does not promise recovery of independent providers. |
| Q-147 | Safe retry cap | Up to 2 retries after first attempt for transient safe read/compute tasks, bounded backoff respecting provider limits. | 3 retries may improve recovery but cost time/AI spend; configurable cap requires safety maximum. Paid retry requires budget and authorization. No automatic replay of ambiguous external writes, no retry of denied permission/quota exhaustion or unsafe operations. |

Round 3 targets subsequently accepted; runtime validation remains pending. No architecture, scheduled backup, encryption configuration, or technical test performed.

## Round 3 accepted answers — 2026-12-28
- Q-143/R-136: encrypted full backup daily, on demand, and before risky migrations; private recovery copy and restore verification. Backup cadence is distinct from recovery point objective.
- Q-144/R-137: routine rolling retention 30 days; deleted data must not silently return from backups, disclose retention and affected relationships.
- Q-145/R-138: RPO <= 5 minutes for recorded changes after major failure. Daily backups alone cannot guarantee this; assess an additional durable recovery/replication/change-log mechanism and its total cost, independently of full backup schedule. No selected architecture or guarantee.
- Q-146/R-139: RTO <= 1 hour for core authenticated access and data restoration. Excludes independent provider recovery; measure end-to-end from detected major outage to functioning core workflow in representative conditions. Detailed test scenario and recovery scope to be confirmed.
- Q-147/R-140: at most two additional retries (three total attempts) for safe, permitted transient read/compute tasks; respect backoff, authorization, budget, cancellation and provider constraints. Ambiguous side effects require verification; stop if uncertain. No retries to bypass rate/permission/allowance restrictions.
- RPO and RTO are accepted product targets, not verified guarantees; if validation indicates infeasible or disproportionate cost, report measurable gaps/alternatives and obtain PO decision before reducing target.

## Round 4 — initial proposals (historical; see accepted answers below)
| ID | Topic | Proposed default | Trade-off |
|---|---|---|---|
| Q-148 | Availability | 99.5% core availability during defined intended operation; measure core separately from external integration and powered-off local-device periods. | 99.9% may require costly redundancy; best effort simpler but not measurable. Observation window/maintenance treatment to be agreed in session 09. |
| Q-149 | Interactive performance | p95 <= 1 second for ordinary core interaction under agreed representative conditions; background AI/import/fetch measured separately; progress remains visible. | 2–3 seconds more forgiving on low-cost hardware; target not proven. |
| Q-150 | Offline/degraded mode | Local core records/workflow remain usable without AI and providers when deployment supports local access; no requirement for offline disconnected access to a remote app unless scoped. | Cached read-only or full offline editing/sync across deployment modes increases complexity, security and conflict risks. |
| Q-151 | Accessibility | Target WCAG 2.2 AA for scoped UI, including keyboard navigation, accessible states and contrast; validate before claiming conformance. | Core-flow accessibility with deferred full audit reduces early test effort; no inaccessible functionality intentionally designed. |
| Q-152 | Maintainability and release gates | Automated core workflow/security/data-integrity checks plus migration backup/rollback plan before release. | Comprehensive regression checks of all scoped functions on each release cost more but reduce regressions. |

## Round 4 accepted answers — 2026-12-28
- Q-148/R-141: no fixed uptime percentage/SLA during MVP. Measure interruptions and degraded availability; independent external providers and powered-off local device periods reported separately. RPO/RTO unaffected.
- Q-149/R-142: p95 ordinary core interactive operation latency <= 1 second; exclude AI, network-integrated fetch and bulk imports from this target and measure them separately. Agree representative workload, device/deployment, sample and timing definition in session 09; no performance claim yet.
- Q-150/R-143: basic local functionality without unavailable external services/internet. When the deployment provides local access, retain ordinary local read/edit/manual workflows; no mandatory full disconnected cloud cache/edit/sync. No external operation attempted while unavailable, use manual or deferred outcomes.
- Q-151/R-144: WCAG 2.2 AA target for the entire scoped MVP UI; verify via automated and manual accessibility tests before claiming conformance.
- Q-152/R-145: automated core workflow/security/data integrity checks and rollback plan before release; risky migrations require backups. Test design, release process and implementation selected later.

## Final elicitation round — initial proposals (historical; see accepted answers below)
| ID | Topic | Proposed default | Trade-off |
|---|---|---|---|
| Q-153 | Interactive session security | Lock after 30 minutes inactivity, authenticated unlock, configurable later; 2FA requirement remains. | Longer timeout reduces friction but increases unattended session exposure. Lock does not implicitly cancel independent approved tasks or extend grants. |
| Q-154 | Incident containment | Stop affected action/integration, alert owner, suspend all external/AI actions on systemic/unknown incident, resume after review. | Global pause for every suspicious event is simpler but may unnecessarily block unaffected local work. No unauthorized recovery or write. |
| Q-155 | Monitoring | Private status/dashboard and alerts for critical outages/security, backups and cost; redact evidence, no unauthorized external telemetry. | Fewer alerts reduce noise, but can delay recovery; delivery channel and thresholds later. |
| Q-156 | Device support | Responsive desktop/mobile interface for core scoped workflows (including review/approval); no native app requirement. | Desktop-first can reduce MVP design/test work but makes mobile use less convenient. Exact support matrix TBD. |
| Q-157 | Dependency/security maintenance | Automated release checks and weekly vulnerability review; critical unresolved security findings block release, incidents handled separately. | Monthly review lowers overhead; important provider/dependency changes still require revalidation. |

Final-round answers subsequently accepted; retained technical validation and economic gates remain.

## Round 5 accepted answers — 2026-12-28
- Q-153/R-146: default lock after 30 minutes of inactivity with authenticated unlock; no relaxation of mandatory 2FA. Existing separately authorized background work does not gain duration or authority from interactive session status. Exact session and recovery policy TBD.
- Q-154/R-147: stop affected functions/integrations and notify owner; suspend all external and AI operations for serious/systemic or uncertain-scope threats until reviewed recovery. Where feasible, allow independently safe local access without bypassing protection.
- Q-155/R-148: private health/status panel and alerts for faults, security, backup and costs; redacted metadata, no unapproved external monitoring ingress or data transfer; severity and notification channels TBD.
- Q-156/R-149: responsive desktop/mobile UI for core workflows, including review and approval; no selected web/native technology, exact supported device/browser matrix TBD.
- Q-157/R-150: automated dependency/vulnerability checks before deployment and weekly security review; unresolved critical findings block release; incident recovery policy independent. No scheduled action or CI configured.

## Consolidated session 07 sign-off summary

All 25 elicitation questions Q-133–Q-157 are accepted, with corresponding requirements R-126–R-150. Approval of this session confirms the design direction/targets and not actual compliance or rollout.

| Area | Binding accepted direction / objective | Evidence required |
|---|---|---|
| Identity and session | Single owner, no public registration, mandatory app sign-in and 2FA everywhere; 30-minute inactivity lock; protected persisted credentials, disconnection and revocation | Synthetic local/remote authentication and lock/recovery/credential/revocation tests; key/factor recovery design |
| Privacy and encryption | Encryption at rest and in transit; hybrid minimized AI context; necessary name/surname/phone/email permitted only for approved provider/purpose, restricted sensitive content local/manual, no credentials in prompts; minimal recruitment metadata/excerpts/links; explicit retain/delete on disconnect | Synthetic payload/scope/category checks, applicable provider policy and consent, encrypted backups/restore, revocation/deletion, no private public content |
| Agent/action safety | 24-hour default one-time high-risk grant; material changes/expiry/revoke/use invalidate. Flag malicious external instructions and block affected action for review; incident containment, critical or uncertain systemic threat pauses all external/AI operations | Permission and adverse input/action tests, uncertain side-effect reconciliation, owner-reviewed safe recovery |
| Durability | Encrypted daily/on-demand/pre-migration backups; 30-day retention; RPO <= 5 min, core RTO <= 1 h; no deleted-data resurrection | Synthetic destructive restore with verified timestamps and data integrity; extra recovery mechanism beyond daily backup, total cost and feasibility; provider outage separate |
| Reliability and economics | At most two additional safe transient retries, no blind/unauthorized side-effect retry, budget/approval respected; basic local offline/manual workflow; no fixed MVP uptime percentage | Failure/outage/429 simulations, recovery, cost ledger and no retry on invalid grant; observe uptime separately |
| Performance and access | p95 <= 1 s ordinary core operations; differentiated asynchronous task measurements; WCAG 2.2 AA objective across scoped MVP; responsive desktop/mobile core flows | Representative environment/data/workload benchmark, manual/automated accessibility and viewport tests; no conformance or performance claim until measured |
| Operability and release | Private dashboard/alerts for errors/security/backups/cost; technical diagnostics <= 1 year separated from business/approval history; automated core/security/integrity and dependency/vulnerability checks before deployment; risky migration backup/rollback; weekly review; block critical findings | Redaction/notification trials, retention, simulated critical release failure and rollback, review evidence |

### Principal risks and deferred decisions
- RPO 5 minutes and RTO 1 hour are strict compared with daily backup and single-user cost goals. Test additional recovery options, cost, recovery scope and provider-independent gaps; do not lower targets without PO decision.
- Mandatory 2FA everywhere requires secure account recovery/lockout handling and authentication flow. Final factor, unlock, session validity, key management and recovery mechanism depend on architecture; no bypass permitted.
- Hybrid contact-data handling, mailbox and other provider permissions need provider policy/security assessment and minimal data transfer. Define restricted categories, retention/deletion propagation and credential rotation in implementation design and test before live data.
- Whole MVP WCAG AA, p95 <= 1 second, responsive core workflows and release checks may add effort. Session 08 prioritizes features; session 09 fixes measurement definitions, supported environment, representative fixtures, severity/quality thresholds and acceptance evidence. Accepted targets must not be silently reduced.
- Incident severity/recovery thresholds, notification channels, diagnostic cleanup details and weekly-review implementation remain to be designed. Existing mandatory privacy/authorization/cost gates persist.
- “No fixed uptime percentage” does not remove recovery objectives, interruption visibility, backup checks or security gates.
- Full offline cloud sync, public registration/multi-user functionality and final architecture are not in approved scope by this session; scope to be confirmed in session 08. No technical/runtime tests performed, no provider or implementation selected.

## Session exit
Q-158 is OPEN for explicit PO approval of the consolidated session 07 conclusions and validation obligations. Do not mark the session closed until approved. Once approved, move to session 08 (MVP scope, priorities, non-goals).
