# Quality, Metrics, Acceptance & Risks — session 09

Status: IN DISCOVERY — round 1 directions accepted Q-175–Q-179, round 2 Q-180–Q-183 pending, 2026-12-28. Sessions 01–08 approved, including scope/priorities Q-174. No measurements, benchmark results, implementation, external access, paid tasks or final architecture approved.

## Existing accepted baseline (do not ask again)
- G-001/G-003/G-005: reduce manual browsing and balance time to employment with quality; target signed employment in less than six months from active search start, not a guarantee or sole system acceptance criterion. Desired review 5–10 minutes/day and recruitment management at most 30 minutes/week excluding interviews/tasks. Historical browsing-only baseline unavailable (CR-01/16/31; CD-03).
- CR-06: meaningful lawful automated market coverage required, manual fallback alone insufficient. No named portal or whole-market completeness guaranteed. CR-02/19/27/28: no fabricated claims, unapproved actions or private publication, authorized access only, no AI source extraction, no paid dispatch without authorization. These hard rules are not negotiable averages.
- CR-22/23: independently validated SIWC/API if feasible, alternative benchmark, lowest-cost adequate model, PLN 50 monthly AI cap / 80% warning, cost forecast and required prior paid approval, 30 active usage days and weekly review. Non-AI fallback.
- CR-26–32: mandatory owner login/2FA, encryption, max two bounded safe retries, RPO <= 5 min/RTO <= 1h, routine backups 30 days, p95 <= 1s ordinary core operation, WCAG 2.2 AA objective, responsive workflows, release automated tests and rollback. No fixed uptime percentage. Evidence and technical feasibility still needed.

## Round 1 — accepted metric decisions

| Question | Metric / acceptance decision | Accepted result / outstanding evidence | Related groups / planned validation |
|---|---|---|---|
| Q-175 | Meaningful coverage of relevant active jobs | Measure lawful independent representative coverage first; no preselected numeric threshold. Proposed starting design ≥50 unique relevant verified-active listings over 14 days for defined mission/market, adjust to lawful source access and sample adequacy. Report numerator/denominator, overlap, missing/unknown, source mix and limitations. Determine threshold and viability with PO after pre-implementation validation, before dependent implementation. Insufficient sample NOT EVALUABLE, not pass. | CR-06/08/09/25, TV-09–12/20/21 |
| Q-176 | Recommendation relevance | Minimum 80% assessed unique confirmed recommendations judged relevant against mission; distinguish unrated items and report assessed sample size and false negatives on labeled reference; Q-181 protocol pending. | CR-05/09/10/16, TV-06/20/21 |
| Q-177 | Application preparation time | NOT a product success metric or release KPI, no mandatory manual baseline or percentage reduction goal (PO clarification supersedes selected baseline-first answer). Value of less manual work retained; previously accepted review/management goals and technical duration/cost telemetry separate. | CR-11/16/31; no new time study |
| Q-178 | Listing availability | Daily digest includes separate clearly marked unknown/unverified section; confirmed recommendations only verified active; expired archive, failed request never proves expiry, owner can verify manually. Freshness Q-180 open. | CR-07/08/10, TV-09–12/20–21 |
| Q-179 | AI model task suitability | Benchmark eligible models by comparable task-specific qualitative suitability and cost; ongoing improvements by owner. NO fixed global AI quality/correction-rate KPI, no later mandatory numerical threshold. Required correctness/factuality, provenance, output usability, security, explicit approvals and no fabrications/unauthorized action/budget bypass remain hard gates. Task diagnostics and qualitative feedback inform routing, not a product score. Relevance 80% separate. | CR-02/09/11/19/21–23, TV-06/13/20/21 |

Coverage and recommendation relevance ratios apply to scoped evaluation samples, not all jobs or future tasks; record denominators and limitations. Small samples and unknowns do not establish acceptance. No preparation-time or general AI quality metric was approved; do not introduce these as KPIs in future sessions. Approved correctness/safety and availability constraints remain.

## Round 2 — proposed measurement and acceptance protocol (OPEN)

| Question | Decision | Recommendation | Groups |
|---|---|---|---|
| Q-180 | Availability freshness | Maximum 24h since last permitted successful check; recheck when material change or stale before preparation/handoff; respect limits, unknown if unable | CR-06–08/10 |
| Q-181 | Relevance measurement | Optional explicit ratings during review plus representative periodic sample (target ≥30 evaluated where available); unrated and unknown availability excluded from precision denominator; report sample size/false negatives | CR-09/10/16 |
| Q-182 | Release defect tolerance | Block critical and high-severity core/security/privacy/data issues and missed Must gates; nonblocking low/medium only with documented workaround, risk, owner and explicit PO acceptance | CR-25/28/30–32 |
| Q-183 | Release sign-off evidence | Automated scoped Must checks plus representative manual E2E synthetic walkthrough with PO and necessary approved private controlled checks. Explicit PO sign-off, no real sending during validation. No new pilot period; 30 active-day cost review after release | CR-01/19/25/32 |

## Remaining session 09 work (not questions yet)
Define representative test data/workloads, qualitative task suitability and provenance checks (not a general AI score), market sample inclusion and adequacy, privacy-safe metric instrumentation, exact acceptance evidence and release criteria, risk register with impact/likelihood/mitigations/owners/decision triggers, recovery/performance/accessibility verification and separation of Technical Validation before build vs release tests vs post-release outcome/economics. Do not repeat already accepted constraints; record only material new decisions in current CR/CD cards and traceability. No actual tests. 
