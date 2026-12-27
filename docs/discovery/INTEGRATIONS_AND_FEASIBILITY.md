# Integrations & Feasibility
Status: APPROVED (Q-132, 2026-12-27) — desk feasibility; technical validation not started
Session 06. Evaluate source access, restrictions, communication integrations, document formats and permissions (Q-094–Q-098). Carry Q-077 and Q-081: compare commercial API, local models, self-hosting, BYOK and hybrid execution on cost, licensing, quality and operational feasibility. Billing selection deferred (Q-079). No provider, final architecture or implementation approved. Validate access and terms before claiming feasibility; manual fallback remains available. No personal data in public repository.

## Accepted integration direction
- Support Polish and international job sources with configurable target markets.
- Use permitted automated access methods and manual import fallback; minimize unnecessary token consumption, including for sources without APIs.
- Read recruitment messages, propose status updates, prepare replies and send only with explicit authorization.
- Support PDF, DOCX, Markdown, plain text, image import and structured data exchange formats; detailed import/export matrix remains open.
- Provide central integration management with permission scope, connection status, testing and disconnection.
Proposed token-efficient ingestion: permitted retrieval, deterministic extraction, deduplication/change detection, deterministic filtering, targeted semantic analysis, persistence. This is a conceptual proposal, not approved implementation. No source access or provider terms verified yet. Next: Q-099–Q-103. Economic feasibility remains open.

## Accepted source efficiency and feasibility gates
- Do not use AI for job-source extraction, including fallback; report parser failure.
- Reuse analysis results and reanalyze only after material changes to listing, career knowledge or matching criteria.
- Use bounded permitted recovery attempts, expose integration status and propose alternatives.
- Provide internal calendar and optional external calendar integrations; external event creation requires approval.
- Before MVP inclusion, verify integration access, terms, costs, data quality, stability, limits and alternatives.
Q-099 applies to job-source extraction, not semantic analysis or unrelated document import. Next: Q-104–Q-108 economic feasibility assumptions. No actual provider prices, terms or integration access verified yet. Billing remains deferred.

## Accepted economic scope
- Limit initial economic analysis to single-user MVP.
- Measure total cost including models, infrastructure, storage, maintenance, licensing and cost per active user.
- Choose the least expensive model meeting task quality requirements.
- Keep non-AI functions available during AI unavailability; allow deferral or manual completion.
- Defer customer credit policy until economic evidence is available.
PO preference: start with an authorized OpenAI connection for single-user MVP and measure actual consumption before selecting long-term AI delivery. Proposed experiment, not provider or architecture approval. Official documentation checked 2026-12-27: API billing is separate from ChatGPT Plus; eligible participating tools may use authorized shared allowance, but Career OS eligibility is unverified. API responses expose token usage. Never reuse session credentials or commit keys. Sources: https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus ; https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform ; https://help.openai.com/en/articles/10478918-reviewing-api-usage-and-costs . Q-077 remains open; Q-079 and Q-108 deferred. Next Q-109–Q-113.

## Accepted single-user economic experiment
- Verify authorized Sign in with ChatGPT eligibility first; fall back to OpenAI API key if unavailable.
- Set single-user MVP AI experiment monthly spending ceiling to PLN 50, excluding other infrastructure.
- Measure usage, cost, model, task type, duration, cache, retries and result quality; distinguish unavailable metrics from zero.
- Review economic results after 30 active usage days, with weekly cost reviews.
- All integrations are optional; available capabilities depend on connected services.
No account credentials or keys configured. Authorized subscription access eligibility remains unverified. Monthly spending ceiling enforcement, currency conversion, taxes, and telemetry availability need validation; do not assume provider billing alerts enforce hard caps. Thirty active usage days may span multiple billing months. Q-077 remains open for enforcement; commercial billing deferred. Next Q-114–Q-118. Source access evidence still outstanding.

## Accepted integration constraints and controls
- Warn at 80% of AI budget; estimate costs before execution and block tasks predicted to exceed the limit; allow explicit manual budget increases.
- Prioritize Polish IT job boards, LinkedIn, employer websites and public institutions for feasibility research.
- Allow full mailbox access with explicit consent; processing scope and privacy safeguards require separate approval.
- For unsupported submission integrations, prepare materials, redirect to form, provide copyable answers and allow user confirmation of submission.
- Maintain an integration registry with feasibility status, access methods, restrictions, costs, evidence, verification date and alternatives.
Q-077 MVP cost policy resolved by Q-110/Q-114; hard-cap enforcement remains unverified. Proposed privacy safeguard: deterministic recruitment-message filtering before LLM processing; full mailbox permission does not imply unrestricted AI processing. Security approval pending. Source feasibility report remains outstanding; no provider access verified in this round.

## Preliminary evidence
See INTEGRATION_REGISTRY.md. Official OpenAI open-source authorization path identified; eligibility remains unverified. No integration passes all feasibility gates. Further research required before approval.

## Direct integration preference and account eligibility
- Prefer direct job portal integrations over aggregators, subject to permitted access and feasibility.
- Require technical validation before final MVP integration inclusion.
- Continue feasibility research across AI access, job sources, communication, calendars and ATS.
PO requests investigation of Free account support. Proposed target, not guaranteed inference entitlement. Official sources checked 2026-12-27: https://developers.openai.com/siwc/quickstart describes eligible Plus/Pro inference; https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites says supported OSS tools remain available to all users; Free inference entitlement remains unverified. https://developers.openai.com/siwc/token-sharing-open-source distinguishes local/open-source from paid or remotely hosted apps requiring separate access request. Test Free and paid accounts separately, with explicit consent and synthetic data. No technical tests performed. Other integration research remains outstanding.

## Accepted validation scope
- Support non-AI operation and eventually alternative providers or local models if Free inference is unavailable.
- On allowance exhaustion offer wait, manual completion or alternative model; paid execution requires prior approval.
- Evaluate local and cloud deployment before architecture selection.
- Validate ChatGPT Free, Plus, standard API and one alternative model.
- Retain manual import and consider permitted alternatives including aggregators when direct integration fails.
- Use synthetic data first; controlled real-data tests only in private environment.
- Complete desk research in Discovery; perform technical validation separately before implementation.
Proposed lifecycle: Discovery, Technical Validation, Architecture & Design, MVP Implementation, MVP Evaluation, Product Evolution. Only separation of validation before implementation is approved; remaining lifecycle labels are proposed. Desk research outstanding; no technical tests performed.

Q-129–Q-131 accepted. See TECHNICAL_VALIDATION_PLAN.md. Integration requirements elicitation complete; desk research and PO session approval outstanding.

## Desk research checkpoint — 2026-12-27

See [Feasibility Report](FEASIBILITY_REPORT.md), [Integration Registry](INTEGRATION_REGISTRY.md), and [Technical Validation Plan](TECHNICAL_VALIDATION_PLAN.md). Earlier statements about pending research and preliminary evidence are historical, superseded by this checkpoint. The report covers 29 entries with 51 source references and 22 planned test scenarios; all runtime statuses remain NOT TESTED. In particular:
- Authorized local/open-source Sign in with ChatGPT is a credible candidate; Free inference remains unverified, and remotely offered/paid deployments require separate eligibility. Standard API is independently metered. OpenAI now documents optional hard spend limits with enforcement delay; verify actual settings and preserve Career OS pre-task budget guard.
- Official JJIT MCP is restricted to supported assistant servers, not an available direct Career OS interface. NFJ terms restrict repeated extraction; Pracuj direct access and current full terms unverified; LinkedIn posting API is not candidate search. No unattended source collection without rights. Employer/ATS APIs, CBOP historic export and aggregators are candidates conditional on rights/quality/limits/cost.
- Google Personal OAuth mode is a candidate for one-user testing; mail/calendar scopes and policy/fees remain validation and security gates. Full mailbox access is not unrestricted data processing, and no send or submission is authorized by this report.
- Proposed independent benchmark: Qwen3-8B, not a final model choice. Proposed internal document exchange/ICS and source onboarding are test candidates, not approved formats or architecture.
- Correct historical inconsistency: Q-077 single-user cost-control policy resolved by Q-110/Q-114 (R-101/R-104); R-075 and D-080 preserve older provisional direction, enforcement and future commercial billing remain open. R-042/Q-043 excludes proactive follow-up drafting; Q-096 permits replies to incoming recruitment messages.

All material evidence gaps are tracked in the registry and validation plan. Q-132 was explicitly approved by the PO on 2026-12-27; session 06 closed. No implementation, technical tests, account connection, real-data processing, or spend.

## PO clarification following session 06 discussion — 2026-12-27

- Subject to successful authorized validation, support both Sign in with ChatGPT and standard OpenAI API key integration in the single-user MVP. Prefer eligible subscription access for normal use, but API is also an intentional evaluation route, not merely an outage fallback. Measure its actual incremental cost during the first 30 active usage days even if SIWC works. The user explicitly selects or approves paid execution; the existing PLN 50 monthly AI cap and PLN 40 warning apply across incremental paid AI usage. No additional testing spend is authorized; no automatic API switch or duplication of every task. Architecture remains open and selected integrations can be enabled only after validation.
- Assess combined permitted source coverage against a defined, lawful reference sample for the configured market, not merely the number of connected sources. Proposed metrics: unique relevant active opportunities found/reference opportunities, unique contribution, overlap, freshness and missing source reasons; actual market denominator not known, sampling and accepted target to be fixed in sessions 08/09. If coverage is insufficient for the core job-search outcome, ask PO to substitute, reduce scope or block implementation.
- Use deterministic ingestion/filtering and task-appropriate model selection: candidate cheap model for fit tasks, higher-quality model for evidence-sensitive CV work, stronger reasoning for strategy (if later in scope); no AI extraction; actual routing, quality thresholds, model/provider selection and strategy scope not decided. Select cheapest model meeting quality threshold, never escalate to paid execution silently.
- For a personal single-user MVP, a dedicated recruitment mailbox is a supported low-noise configuration; full mailbox delegated read remains an accepted option after consent, but spam and unrelated messages should be filtered, processing and sending permission separated, and sensitive third-party content remains subject to policy/security review. Do not select or connect a real account during Discovery and do not assume a dedicated mailbox removes privacy, retention or transfer obligations.

These refinements supersede any fallback-only reading of Q-109/R-115. They do not authorize actual tests, spending, account access or implementation. Q-132 subsequently approved; session 06 closed. Hereafter refer to session 07 for security gates.
