# Feasibility Report — Session 06

Date: 2026-12-27 | Status: APPROVED IN DISCOVERY (Q-132); technical validation NOT STARTED | Scope: single-user Career OS MVP discovery (Q-094–Q-131 and Q-077/Q-081). This is **not** a technical validation report.

## 1. Executive conclusion

Career OS is feasible in principle as an assisted, user-controlled job-search and career-memory workflow with manual input/handoff and optional integrations. This is not a guarantee of implementation effort, economics, recommendation coverage, or compliance. No external service has passed all Q-103 gates and no provider, deployment topology, SDK, database, schema, commercial model, or MVP scope is selected. The largest uncertainty is automated candidate-side access to priority Polish job boards; a strong product that requires automatic coverage of those boards cannot be promised yet. The initial workflow must be usable without any provider or AI. Session closure approves the findings and validation plan, not external access. PO explicitly approved Q-132 on 2026-12-27.

| Area | Desk conclusion | Proposed next action |
|---|---|---|
| AI | Authorized Sign in with ChatGPT exists for eligible local/open-source users; Plus is a credible candidate; Free inference entitlement is not evidenced. | Test Free and Plus separately (identity ≠ inference), then API with paid authorization, then one independent local model. |
| Polish IT sources | JJIT official MCP is restricted to supported assistant servers; NFJ terms prohibit repeated extraction; Pracuj candidate-search permission unestablished; LinkedIn posting API is not a search API. | Do not connect or scrape these as direct sources without written sanctioned access. Request feed rights in validation; preserve manual work. |
| Public/international sources | Civil service eRekrutacje has official alerts; CBOP has a historical export interface; employer/ATS posting APIs and Adzuna offer documented routes subject to suitability/rights. | Validate official employer postings first where rights clear, then approved aggregator if direct coverage fails. |
| Communications/calendar | Gmail/Graph/Calendar have delegated permission contracts and documented limits; Google Personal mode is particularly relevant to single-account MVP. | Synthetic account tests after Discovery, separate read/write grants; privacy/security acceptance before real mailbox. |
| Documents/portability | Established open/interoperable formats; local/private processing feasible in principle. | Validate import/export, rendering, OCR failure handling and full backup/restore without choosing a stack. |

Reviewed 29 registry entries, including 51 primary/publisher references; by desk status: 9 CANDIDATE, 5 UNVERIFIED, 5 RESTRICTED, 6 CONDITIONAL, 4 INTERNAL. All 29 have technical status NOT TESTED. Counts include local/internal capabilities, not 29 connected services.

## 2. Research method and scope boundaries

Read the approved product vision, requirements, questions and decision history. Searched current first-party documentation, official terms, policy, API references and vendor help (source index §10). Reviewed evidence available on 2026-12-27; some sources are older (notably CBOP), and provider pages change. A documented method is evidence of a published interface, not proof of permission, runtime access, data quality, cost, or reliability. Unlocated terms or missing documentation are marked unverified, not assumed permissive or nonexistent.

Q-103 gates per integration: (1) permission and access for this purpose/account/deployment, (2) applicable terms incl. retention/reuse/attribution, (3) price and total cost, (4) completeness/accuracy/freshness of data, (5) stability, (6) quotas and recovery behavior, (7) viable fallback. Q-120 requires a successful authorized technical validation before final inclusion. Q-129 evidence demands repeatability, expected vs actual, cost, performance, limitations, and evidence. Q-130 failure disposition is PO-controlled. No API invocation, credential exchange, contact with vendors, account action, scraping, or real-data test occurred; research read public documentation only.

Registry statuses separate desk feasibility from technical results. A permission failure is a stop, not an invitation to reverse-engineer endpoints, use personal session cookies, automate a protected UI, bypass rate limits or use a proxy. Manual entry remains subject to applicable rights. No public repo contains personal information.

## 3. AI access and economic feasibility

### 3.1 Authorized subscription path vs alternatives
S01–S04 document distinct identity and optional plan-usage scopes, an OSS/local authorization flow, model discovery and eligible Responses API inference. Sign-in itself does not confer inference or access to conversation history, memory or API keys. The OSS quickstart and example name Plus/Pro for inference; the Help Center says supported open-source tools remain available to all users but does not establish Free inference. Treat Free as unknown, not as supported or definitively impossible. Test a Free account separately with credit use disabled. Check granted plan scope and successful completed inference, not just login. Eligible Plus draws from shared plan allowance; app limits are caps, not additional usage. Quota exhaustion, allowed credits, identity sign-in and service outage are distinct statuses. No automatic credit purchase, paid fallback, or reuse of ChatGPT session tokens. Do not claim existing account history is imported.

The local/open-source/personal use route is genuinely promising, but the actual project and distribution must qualify. S02 describes locally hosted apps and self-hosted runtimes and directs paid/remotely hosted apps to an interest form. Distinguish a personally operated self-hosted host from a remotely distributed commercial service; require written or documented eligibility for the actual topology before any cloud authorization. Do not infer cloud eligibility from local success. Commercial sign-in also has limited partner availability. No registration yet.

| Option (Q-081) | Benefits | Trade-off and cost components | Gate |
|---|---|---|---|
| Authorized existing ChatGPT plan | Low incremental cash cost when within an eligible allowance; user already controls plan | Shared allowance, model/feature eligibility and variable limits, subscription cost still exists, portability constraints | Free/Plus and local vs remote eligibility; actual completed request; allow no paid credits |
| Standard commercial API | Published per-model tariffs and usage, comparatively portable contract | Metered costs, separate billing, billing/FX/tax uncertainty, network and retention | Explicit authorization, measured quality, budget reserve, provider data terms |
| BYOK | User controls key and account; smaller product billing scope | Same API economics; secure key storage/rotation; more onboarding effort; no safety exemption | Test project-scoped key and revocation without exposing credentials |
| Local open-weight | Offline inference possible, no external prompt transfer once properly isolated, weight availability reduces vendor dependency | Hardware/RAM, electricity, speed, model quality, updates, license and inference-runtime conditions | Compare same PL/EN tasks and real device resources, verify artifacts/licenses |
| Self-hosted or rented model | More controlled runtime/region; model portability | Fixed idle spend, networking, ops and security; single-user utilization may make it expensive | Benchmark actual host quote, cold start, throughput, compliance and shutdown |
| Hybrid | Select cheapest adequate route task-wise, retain non-AI and provider alternatives | Added routing, monitoring/security complexity and risk of unintended paid execution | No silent provider switch; consent and quality gate per task |

Q-131 proposed comparison model: **Qwen3-8B** (I-004), publisher model card Apache-2.0 and multilingual family [S10–S11]. A modest-sized independent open-weight alternative is a reasonable benchmark candidate, not an endorsed production model, not an assumption that it runs acceptably on the user's actual device. Verify exact model artifact, license and runtime/quantization dependencies; benchmark PL/EN truthfulness, structured outputs, latency, RAM/VRAM, energy. gpt-oss-20b [S12] is an open-weight comparator with documented Apache-2.0 and vendor-estimated 16 GB memory, but it does not diversify publisher as much and may demand more resources. Test one alternative initially; no final model selected. Benchmark same input, accepted fact ledger and assessment rubric, with no fabricated experience allowed.

### 3.2 Budget, telemetry and 30-active-day experiment

Accepted monthly AI cash ceiling PLN 50, alert at PLN 40, predicted-over-limit block, manual increase only. Budget is separate from other TCO and separate from shared ChatGPT allowance. API billing is independent of subscriptions [S05]. Current API help describes optional enforced organization/project and, where available, key hard limits; enforcement is delayed so actual recorded spend can overshoot [S07]. Older soft-limit-only guidance must not be used as proof that no hard-limit option exists. Verify actual account settings; no provider cap alone meets pre-task blocking.

Proposed conceptual guard (not an implementation): forecast max input/output/tool/feature costs with current model/service-tier tariff, reserve for bounded retries, translate conservatively into PLN incl. applicable FX/tax and margin; check confirmed spend + unsettled estimates + active reservations + proposed cost before any paid request; block if forecast exceeds limit or reliable estimate unavailable. Reconcile reported actual usage and release reservations; preserve monthly boundaries and unresolved usage; no double billing attribution; trigger warning at 40 PLN forecast/actual and show reasons. Provider-side hard limit as extra protection if available, not as a guarantee against overshoot. For existing-plan usage, monitor provider quota separately; unknown price/allowance is unknown, not zero. Included usage may have zero incremental cash cost while subscription cost remains in TCO. If allowance ends: wait, manual completion, alternative model explicitly selected; paid work requires informed approval even inside budget.

Example (illustration only, NOT a measured exchange rate or projected consumption): 100 tasks × 4,000 new input tokens + 1,000 output = 0.4M input / 0.1M output. At hypothetical USD 2 / USD 10 per million, USD 1.80; at illustrative 4 PLN/USD, 7.20 PLN pre tax/fees. Cache, retries and metered tools change this amount; input cached and cache-write tariffs must match provider/tier. Use actual price table [S06], applicable taxes/FX and real usage [S08] before authorization. Do not predict a number of CVs or jobs within 50 PLN until usage measured. Cost per accepted task matters more than cost per raw token.

Track per task: run ID, type, provider/account tier (not identity), model/version, timestamps/duration, requested vs actual tokens by input/cached/output and other billed units if exposed, retry count, cache hit/key version, outcome, verification quality rubric, approval, estimated/actual/unknown cost, currency, rate source/date, budget before/after, provider limit/status. No candidate personal content in logs. Aggregate by task type/model/week/month, compare task success and repeated calls, record manual time/cost. Thirty **active usage days** (proposed definition: day with a meaningful Career OS workflow, track AI-active subset) may span months; review weekly across period, reconcile by billing month, capture two separate counts. Proposed definition and cost allocation questions for sessions 08/09. Do not prescribe billing for future customers (Q-079/Q-108 deferred).

TCO = incremental AI cash + allocated existing subscription cost (report separately, avoid double counting) + infrastructure (local wear/energy or cloud runtime) + storage/backup/egress + licenses/verification + maintenance/monitoring/support labor; cost per active user = TCO / active users (MVP = one when active). Use quote or measured units for every component, mark unknown, optionally distinguish cash vs allocated economic cost. Estimate low/base/high scenarios after test evidence; zero fee is not zero TCO.

## 4. Job sources, deterministic extraction and availability

Direct preference Q-119 is conditional on access/rights. The following results change the preliminary registry:

- **Just Join IT (I-006):** official first-party MCP offers read-only public job search, details and company info, filters and limited pagination (10/page). It explicitly serves ChatGPT/Claude servers rather than arbitrary local clients [S13]. This is not a direct API available for Career OS; using a model intermediary to scrape/extract would also breach Q-099. Ask about direct structured feed/terms and limits before considering onboarding; no unofficial endpoints. The official user terms recognize database protection [S14].
- **No Fluff Jobs (I-007):** terms identify material extraction and repeated/systematic download restrictions [S15]. The site's alert functionality [S16] is not blanket permission for automated ingestion or model transfer. Request a permitted feed or use manual lawful source handoff. No public candidate-search integration permission established.
- **Pracuj.pl (I-008):** candidate help confirms browsing and alerts [S17]; eRecruiter has employer-oriented publishing/integrations [S19]. The updated terms notice [S18] was located but recoverable page did not contain full applicable text. Do not assume permission or blanket prohibition; obtain current applicable terms/access agreement before automation. Manual source link is the safe fallback subject to terms.
- **LinkedIn (I-009):** official partner posting API sends jobs to LinkedIn, not a general job-seeker search interface [S20]; API terms restrict non-official/scraped content including indirect sourcing [S21]. No public permitted Job Radar search integration established. Use user-controlled links or employer-owned source, not automated browser/session access or brokered scraped data.
- **Is It Fair? (I-010):** documented GET search supports three priority sources and active/expired filters; max 1,000 indexed records/query [S22]. Potential fallback, not automatic license inheritance. Need written evidence for upstream content reuse, personal vs commercial scope, retention, attribution, rate limits, fees, update cadence, stable identifiers and expiry. Compare to direct employer listing and do not assume aggregate matches remain active.
- **Civil service (I-011):** official KPRM page confirms eRekrutacje since 6 Nov 2026 and email notices [S23–S24]; no sanctioned machine search access found. Check current authorized interface with operator, no legacy assumptions. Alert/manual link fallback. Individual institutions (e.g., official NASK career site and BIP) need distinct domain records, rights and validation; no claim that a particular employer is recruiting.
- **CBOP/ePraca (I-012):** official open-data portal carries 2021 documentation of WebService returning compressed JSON for external systems [S25]. Historical evidence only; check current endpoint, secure transport, dataset license, availability and whether it covers relevant IT opportunities; no runtime call made. If unavailable, manual public portal.
- **Employer and ATS (I-013–016/I-029):** public employer-specific APIs are better direct candidates when terms permit intended use. Greenhouse GET job boards [S26], Lever public postings [S27], SmartRecruiters posting interface [S28] describe published positions, but customer-oriented docs do not alone establish third-party reuse. SmartRecruiters distinguishes public and internal data; never request internal-posting access. Employer/ATS mapping requires per-employer approved board identifier, URL, license and test. Workable account jobs/eRecruiter [S19,S51] are not universal candidate discovery endpoints. Other ATS (including Workday, bespoke sites or specialist boards) are **not** approved/inferred; onboard individually.
- **International/alternative sources (I-017–018):** Adzuna documents query endpoints by country and personal search terms, evaluation tier and terms that vary for commercial reuse [S30–S31]; verify available markets, retention/attribution, credentials/limits/price before use. EURES job portal supports cross-border job search through members/partners [S32], not evidence of authorized applicant-side API. EU and foreign direct employer boards can be onboarded per market. No blanket geographic coverage claim.

Conceptual flow for any approved automated source: authorized retrieval (bounded, respect limits) → structured deterministic parsing (or authorized deterministic HTML extraction when no structured source) → validate required fields and provenance → canonicalize/deduplicate → compare material version → deterministic eligibility/filter → semantic matching only for changed and sufficiently relevant data → persist approved results. Minimal necessary input to inference; prior exact result reused when listing content, relevant Career Memory version and match criteria unchanged. Changed evidence/criteria invalidates affected matches; no blanket reanalysis. Store normalized material fingerprint and separate availability check observation, algorithm/model/rubric version (proposed semantics, no schema). Availability-only refresh need not reanalyze unchanged offer. Source conflict: prefer employer, preserve source trails. Missing required field stays unknown, not invented or silently rejected. Distinguish confirmed expired, unverified/stale, unavailable and active; source error never proves expiry. Deterministic parsing failures report error, no LLM fallback, including screenshot/job PDF OCR. Short bounded permissible retries respecting Retry-After; no retries of forbidden access or exhausted quota. Cache validity and recurrence cadence remain to be approved; avoid storing prohibited content.

## 5. Email, calendar and form handoff

Gmail delegated `gmail.readonly` is restricted; `gmail.send` is separately scoped and sensitive [S33]; avoid gmail.modify/full-control scope. Google Auth Platform Personal mode explicitly targets sole creator's account and removes ordinary OAuth verification/user cap/7-day test-token expiry restrictions [S34]; confirm applicability to actual account, restricted data handling and organizational admin policy. Limited audience/testing exceptions exist [S35]; production/commercial app and server-side restricted-scope handling can require verification/security assessment [S36]. These are not waivers of data use restrictions [S37]. Google's current announced Standard tier is no-cost; Gmail/Calendar quotas vary, new tier/billing changes take effect across projects April 1 2027 [S38,S40–S41]; verify per-project actual quota and no scaled billing before enabling. Do not claim unlimited free requests.

Microsoft Graph delegated Mail.Read and separate Mail.Send cover read and sending, with consent depending on account/tenant; avoid Mail.ReadWrite and organization-wide application permissions [S42]. Graph 429 handling respects Retry-After [S43]. Check licensing and metered API list for specific account/use [S44]. Do not assume tenant admin approval or free business access.

PO Q-116 authorizes design direction for access to entire mailbox after consent, not actual mailbox connection in Discovery and **not** unrestricted analysis, ingestion, retention or AI transfer. Proposed security gate: opt-in delegated read for account scope, use deterministic headers/date/sender/candidate thread filters, limit body/attachment access and persistence to recruitment context as much as allowed, show ambiguous matches for review; separate permission for sending; no auto-forward/delete/modify; treat mail content as untrusted; no credentials/PII in logs. Gmail policy limited-use/transfer restrictions and GDPR minimization/security [S37,S50] need specific assessment before external model processing; API data controls [S09] do not automatically apply to SIWC and do not override mailbox policy. If permitted transfers not established, local/manual processing only. Define lawful basis, retention and deletion, consent boundaries and private environment in session 07 before real-data testing. Q-096 reply drafting is distinct from proactive automated follow-ups not selected in Q-043/R-042; sending only by explicit approval of exact recipient/content/attachments; no retry on ambiguous delivery without checking provider or asking.

Internal calendar remains available independently. Google calendar delegated event scopes [S39] and Graph Calendars.Read/ReadWrite [S42] are candidates. Prefer least scope supporting intended read/event operations, write only for approved event details, avoid broad calendar management or guests/notifications by default; confirm timezone/DST and duplication/revocation. ICS [S49] candidate manual interchange, no external write until approval. For ATS submission, Greenhouse/Lever/SmartRecruiters documented submission methods require employer/partner authentication or approval [S26–S29]. No candidate authorization presumed. Q-117 fallback: prepare truthful materials and copyable answers, redirect to employer-controlled form, user submits, then confirms submission; no unsupported claim of sent status. No secrets from employer pages, auto-submission or synthetic test sending to real employer.

## 6. Documents, storage and integration management

Proposed directional format matrix, detailed guarantees pending scope and validation:
| Format | Import | Export candidate | Main issue |
|---|---|---|---|
| PDF | Text PDF; scanned document via deterministic OCR for job content | Rendered CV/letter, verified layout | Fonts, reading order, links, scanned text, password lock |
| DOCX | Text/formatting and original preserved when possible | Editable working documents | Tables, sections, unsupported embedded elements, compatibility |
| Markdown / plain text | UTF-8 incl. Polish diacritics | Plain or Markdown document | Encoding, sanitization, formatting fidelity |
| PNG/JPEG and other agreed images | Image originals, deterministic OCR candidate, report failure | Original in complete archive; no promise of image document renderer | OCR error, dimensions, metadata, malware |
| Structured data | Proposed versioned JSON; optional CSV subsets | Full complete export incl. original/submitted immutable documents, knowledge, history, settings, relations; secrets excluded | Round-trip, version checks, no relationship loss and corruption recovery |
| ICS | Optional calendar import | Optional calendar export | Timezone, recurrence, duplicate handling |

Evidence: PDF [S45], ISO-based Open XML [S46], CommonMark [S47], JSON [S48], iCalendar [S49]. File formats are not proof that arbitrary layout round-trips. Reject corrupt/encrypted/unsupported input with explanation; quarantine malicious/macro/oversized input; validate type/size, sanitize render, prevent external fetch and unapproved remote upload; retain original/hash/provenance where permitted. No AI extraction of job-source content; unrelated CV knowledge import decisions remain distinct, verified claims required. No library, schema, renderer or database selected. Integration panel exposes permission, status, last check, tests, disconnect and alternatives (R-092); disconnect cancels future actions and handles credential removal/revocation; already retained content requires separate deletion semantics. Private local vs cloud storage portability, backups, restore, deletion and residency/terms assessed before selecting vendor. Public GitHub is documentation only.

## 7. Risk register and release gates

| Risk | Impact | Mitigation / owner gate |
|---|---|---|
| F-01 Free inference unavailable | No-cost AI potential reduced | Authorized separate Free test; local alternative/manual; PO confirms trade-off |
| F-02 Direct PL board access denied | Core value/time-saving target at risk | Written authorized route, employer/CBOP/approved aggregator coverage test; PO decides scope or blocks implementation if essential |
| F-03 Aggregator rights or freshness insufficient | Compliance/data reliability | Obtain rights, validate samples/expiry; exclude failing source |
| F-04 Unexpected paid usage/limit | Budget breach | Estimates/reservations, cap with lag defense, no paid switches, weekly reconciliation |
| F-05 Mailbox privacy/provider policy | Sensitive data disclosure | Least privilege, filtered processing, security approval, no real data or external model transfer until clearance |
| F-06 Auth expiry, outages, throttling | Incorrect status or repeated charges | Bounded retries, explicit degraded state, cached timestamps, reconnect/revoke tests |
| F-07 Auto send/submission duplicate | Reputation or irreversible action | Exact dedicated authorization, verify outcome, no blind retry, manual handoff |
| F-08 Local model quality/host cost poor | Inaccurate CV/recommendations or high TCO | PL/EN fact-based tests, compare per accepted task, test hardware, defer |
| F-09 Format/security/portability loss | Career Memory lost or corrupted | Strict import, synthetic round-trip, private encrypted storage/backup, validated restores |
| F-10 Docs change / commercial transition | Prior evidence becomes stale | Recheck policy/fees/access at test, after changes and before commercialization; no consumer billing choice now |

## 8. Proposed validation priorities and decision gates

Priority is validation sequence, not approved feature scope: (1) source rights and actual coverage in intended market plus local SIWC Free/Plus eligibility; (2) deterministic import and low-cost model quality/PLN 50 guard; (3) employer/ATS manual handoff and fallback aggregator if legally authorized; (4) permission and privacy review of optional mail/calendar plus offline/portability; (5) local/cloud TCO and evidence review. Technical Validation runs after Discovery and before implementation (Q-128); no external integration is necessary for basic manual operation. If agreed MVP depends on an unavailable integration, resolve with PO before implementation, not quietly remove it. For each optional service, mark untested until demonstrated; any conditional result needs PO risk acceptance and hard permission/safety gates cannot be waived. Detailed timing/quality thresholds and final MVP feature scope wait for sessions 08/09.

## 9. Session 06 acceptance and residual questions
Q-094–Q-131 directions are accepted; Q-132 explicitly approved the session 06 report and separate validation plan on 2026-12-27. This approval does not grant live account access, authorizations, spending, or implementation. Outstanding evidence: Free inference, private vs remote eligibility, actual direct portal/feed rights and costs (especially Pracuj full terms, JJIT independent access, NFJ agreement, aggregator upstream), current CBOP endpoint, per-market coverage/quality/limits, mailbox security and supported AI transfer, device benchmark and telemetry/FX/guard. These are tracked pre-inclusion gates, not silently closed. Q-077 MVP budget direction is resolved by Q-110/Q-114; older open wording and R-075/D-080 are historical/provisional with actual enforcement and future commercial billing unresolved. Q-079/Q-108 remain deferred. Later sessions should explicitly settle security (07), MVP/prioritization (08), metrics/acceptance and quality thresholds (09), roadmap/architecture handoff (10). No approved architecture or implementation.

## 10. Evidence index

Sources reviewed 2026-12-27 via public documentation/search. URL identifies source, not a live operational test. Negative findings are limited to the reviewed evidence. Older/publisher claims require reconfirmation at validation; this is not legal advice. Where documentation is not sufficient, seek the provider's applicable terms or written permission before accessing.

- **S01** — OpenAI Sign in with ChatGPT quickstart: https://developers.openai.com/siwc/quickstart
- **S02** — OpenAI OSS/local plan usage contract: https://developers.openai.com/siwc/token-sharing-open-source
- **S03** — OpenAI Help — plan sharing and eligibility: https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites
- **S04** — OpenAI cookbook — local app example: https://developers.openai.com/cookbook/articles/sign-in-with-chatgpt
- **S05** — OpenAI separate billing: https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform
- **S06** — OpenAI API price table: https://developers.openai.com/api/docs/pricing
- **S07** — OpenAI API project spend controls: https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform
- **S08** — OpenAI usage/cost reporting: https://help.openai.com/en/articles/10478918-reviewing-api-usage-and-costs
- **S09** — OpenAI platform data controls: https://developers.openai.com/api/docs/guides/your-data
- **S10** — Qwen3-8B publisher model card, Apache-2.0: https://huggingface.co/Qwen/Qwen3-8B
- **S11** — Qwen3 release: https://qwenlm.github.io/blog/qwen3/
- **S12** — OpenAI gpt-oss alternative: https://openai.com/index/introducing-gpt-oss/
- **S13** — Just Join IT official MCP connector: https://mcp.justjoin.it/
- **S14** — Just Join IT user terms (2026-07-14): https://s3.eu-west-1.amazonaws.com/public.justjoin.com/regulations/jjit-users-terms-of-service/jjit__regulamin_uzytkownika_justjoinit_14072026
- **S15** — No Fluff Jobs bilingual terms, Polish clauses 8–9 on p. 46: https://nofluffjobs.com/static/No_Fluff_Jobs_Terms_and_Conditions.pdf#page=46
- **S16** — No Fluff Jobs job alerts: https://nofluffjobs.com/pl/integrations
- **S17** — Pracuj.pl candidate service and alerts: https://pomoc.pracuj.pl/hc/pl/articles/221006147-Czy-Pracuj-pl-znajdzie-mi-prac%C4%99
- **S18** — Pracuj.pl notice of updated terms; linked full text not recovered: https://grupapracuj.pl/prywatnosc/nowy-regulamin
- **S19** — eRecruiter integration FAQ (employer-side publishing): https://media.erecruiter.pl/faq/
- **S20** — LinkedIn Job Posting API: https://learn.microsoft.com/en-us/linkedin/talent/job-postings/api/overview
- **S21** — LinkedIn API terms, restrictions on non-official content: https://www.linkedin.com/legal/l/api-terms-of-use
- **S22** — Is It Fair? search API: https://isitfair.pl/api
- **S23** — KPRM civil-service recruitment notice: https://www.gov.pl/web/premier/nabory-w-sluzbie-cywilnej
- **S24** — Civil service candidate manual (newsletter, p.42): https://www.gov.pl/attachment/6c029af5-788f-4638-969a-1fb86be37527#page=42
- **S25** — CBOP government export service instructions (legacy, published 2021): https://api.dane.gov.pl/media/resources/20210315/instrukcja_pobierania_danych_z_cbop.pdf
- **S26** — Greenhouse Job Board API: https://docs.greenhouse.io/job-board
- **S27** — Lever public postings and apply API: https://github.com/lever/postings-api
- **S28** — SmartRecruiters posting API: https://developers.smartrecruiters.com/docs/posting-api
- **S29** — SmartRecruiters authenticated Application API: https://developers.smartrecruiters.com/docs/application-api
- **S30** — Adzuna API terms (personal use, quotas, licenses): https://developer.adzuna.com/docs/terms_of_service
- **S31** — Adzuna market-specific search API: https://developer.adzuna.com/docs/search
- **S32** — EURES service information: https://eures.europa.eu/eures-services/help-and-support_en
- **S33** — Gmail API OAuth scopes: https://developers.google.com/workspace/gmail/api/auth/scopes
- **S34** — Google Personal OAuth mode: https://support.google.com/cloud/answer/15544987
- **S35** — Google verification exceptions: https://support.google.com/cloud/answer/13464323
- **S36** — Google restricted scope verification: https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification
- **S37** — Google Workspace user-data policy: https://developers.google.com/workspace/workspace-api-user-data-developer-policy
- **S38** — Gmail quota reference: https://developers.google.com/workspace/gmail/api/guides/quotas
- **S39** — Calendar OAuth scopes: https://developers.google.com/workspace/calendar/api/auth
- **S40** — Calendar quotas: https://developers.google.com/workspace/calendar/api/guides/quotas
- **S41** — Workspace standard/scaled usage tiers and rollout: https://developers.google.com/workspace/guides/quota-usage-tiers
- **S42** — Microsoft Graph permissions: https://learn.microsoft.com/en-us/graph/permissions-reference
- **S43** — Microsoft Graph throttling: https://learn.microsoft.com/en-us/graph/throttling
- **S44** — Microsoft Graph metered API list: https://learn.microsoft.com/graph/metered-api-list
- **S45** — PDF standard overview: https://pdfa.org/resource/iso-32000-1/
- **S46** — Open XML format: https://learn.microsoft.com/en-us/office/open-xml/general/how-to-create-a-package
- **S47** — CommonMark specification: https://spec.commonmark.org/
- **S48** — JSON RFC 8259: https://www.rfc-editor.org/info/rfc8259/
- **S49** — iCalendar RFC 5545: https://www.rfc-editor.org/rfc/rfc5545
- **S50** — GDPR official text, especially Art. 5 and 32: https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/
- **S51** — Workable account jobs reference (employer scope): https://workable.readme.io/reference/jobs

## PO clarification following session 06 discussion — 2026-12-27

- Subject to successful authorized validation, support both Sign in with ChatGPT and standard OpenAI API key integration in the single-user MVP. Prefer eligible subscription access for normal use, but API is also an intentional evaluation route, not merely an outage fallback. Measure its actual incremental cost during the first 30 active usage days even if SIWC works. The user explicitly selects or approves paid execution; the existing PLN 50 monthly AI cap and PLN 40 warning apply across incremental paid AI usage. No additional testing spend is authorized; no automatic API switch or duplication of every task. Architecture remains open and selected integrations can be enabled only after validation.
- Assess combined permitted source coverage against a defined, lawful reference sample for the configured market, not merely the number of connected sources. Proposed metrics: unique relevant active opportunities found/reference opportunities, unique contribution, overlap, freshness and missing source reasons; actual market denominator not known, sampling and accepted target to be fixed in sessions 08/09. If coverage is insufficient for the core job-search outcome, ask PO to substitute, reduce scope or block implementation.
- Use deterministic ingestion/filtering and task-appropriate model selection: candidate cheap model for fit tasks, higher-quality model for evidence-sensitive CV work, stronger reasoning for strategy (if later in scope); no AI extraction; actual routing, quality thresholds, model/provider selection and strategy scope not decided. Select cheapest model meeting quality threshold, never escalate to paid execution silently.
- For a personal single-user MVP, a dedicated recruitment mailbox is a supported low-noise configuration; full mailbox delegated read remains an accepted option after consent, but spam and unrelated messages should be filtered, processing and sending permission separated, and sensitive third-party content remains subject to policy/security review. Do not select or connect a real account during Discovery and do not assume a dedicated mailbox removes privacy, retention or transfer obligations.

These refinements supersede any fallback-only reading of Q-109/R-115. They do not authorize actual tests, spending, account access or implementation. Q-132 session sign-off was subsequently approved on 2026-12-27; all technical gates remain open.
