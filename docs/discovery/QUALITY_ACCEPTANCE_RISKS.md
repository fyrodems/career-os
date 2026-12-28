# Quality, Metrics, Acceptance & Risks — session 09

Status: ACCEPTED — Q-175–Q-184 / D-192, 2026-12-28. Session 09 closed, sessions 01–09 approved including scope/priorities Q-174. No measurements, benchmark results, implementation, external access, paid tasks or final architecture approved.

## Existing accepted baseline (do not ask again)
- G-001/G-003/G-005: reduce manual browsing and balance time to employment with quality; target signed employment in less than six months from active search start, not a guarantee or sole system acceptance criterion. Desired review 5–10 minutes/day and recruitment management at most 30 minutes/week excluding interviews/tasks. Historical browsing-only baseline unavailable (CR-01/16/31; CD-03).
- CR-06: meaningful lawful automated market coverage required, manual fallback alone insufficient. No named portal or whole-market completeness guaranteed. CR-02/19/27/28: no fabricated claims, unapproved actions or private publication, authorized access only, no AI source extraction, no paid dispatch without authorization. These hard rules are not negotiable averages.
- CR-22/23: independently validated SIWC/API if feasible, alternative benchmark, lowest-cost adequate model, PLN 50 monthly AI cap / 80% warning, cost forecast and required prior paid approval, 30 active usage days and weekly review. Non-AI fallback.
- CR-26–32: mandatory owner login/2FA, encryption, max two bounded safe retries, RPO <= 5 min/RTO <= 1h, routine backups 30 days, p95 <= 1s ordinary core operation, WCAG 2.2 AA objective, responsive workflows, release automated tests and rollback. No fixed uptime percentage. Evidence and technical feasibility still needed.

## Round 1 — accepted metric decisions

| Question | Metric / acceptance decision | Accepted result / outstanding evidence | Related groups / planned validation |
|---|---|---|---|
| Q-175 | Meaningful coverage of relevant active jobs | Measure lawful independent representative coverage first; no preselected numeric threshold. Proposed starting design ≥50 unique relevant verified-active listings over 14 days for defined mission/market, adjust to lawful source access and sample adequacy. Report numerator/denominator, overlap, missing/unknown, source mix and limitations. Determine threshold and viability with PO after pre-implementation validation, before dependent implementation. Insufficient sample NOT EVALUABLE, not pass. | CR-06/08/09/25, TV-09–12/20/21 |
| Q-176 | Recommendation relevance | Minimum 80% assessed unique confirmed recommendations judged relevant against mission; distinguish unrated items and report assessed sample size and false negatives on labeled reference; Q-181 optional explicit ratings plus representative periodic sample. | CR-05/09/10/16, TV-06/20/21 |
| Q-177 | Application preparation time | NOT a product success metric or release KPI, no mandatory manual baseline or percentage reduction goal (PO clarification supersedes selected baseline-first answer). Value of less manual work retained; previously accepted review/management goals and technical duration/cost telemetry separate. | CR-11/16/31; no new time study |
| Q-178 | Listing availability | Daily digest includes separate clearly marked unknown/unverified section; confirmed recommendations only verified active; expired archive, failed request never proves expiry, owner can verify manually. Maximum 24h since last permitted successful check (Q-180). | CR-07/08/10, TV-09–12/20–21 |
| Q-179 | AI model task suitability | Benchmark eligible models by comparable task-specific qualitative suitability and cost; ongoing improvements by owner. NO fixed global AI quality/correction-rate KPI, no later mandatory numerical threshold. Required correctness/factuality, provenance, output usability, security, explicit approvals and no fabrications/unauthorized action/budget bypass remain hard gates. Task diagnostics and qualitative feedback inform routing, not a product score. Relevance 80% separate. | CR-02/09/11/19/21–23, TV-06/13/20/21 |

Coverage and recommendation relevance ratios apply to scoped evaluation samples, not all jobs or future tasks; record denominators and limitations. Small samples and unknowns do not establish acceptance. No preparation-time or general AI quality metric was approved; do not introduce these as KPIs in future sessions. Approved correctness/safety and availability constraints remain.

## Round 2 — accepted measurement and acceptance protocol

| Question | Decision | Accepted direction (sample design approved for planning, actual test scope separately authorized) | Groups |
|---|---|---|---|
| Q-180 | Availability freshness | Maximum 24h since last permitted successful check; recheck at material change or stale before preparation/handoff; respect limits, unknown if unable | CR-06–08/10 |
| Q-181 | Relevance measurement | Optional explicit ratings during review plus representative periodic sample (target ≥30 evaluated where available); unrated and unknown availability excluded from precision denominator; report sample size/false negatives | CR-09/10/16 |
| Q-182 | Release defect tolerance | Block critical and high-severity core/security/privacy/data issues and missed Must gates; nonblocking low/medium only with documented workaround, risk, owner and explicit PO acceptance | CR-25/28/30–32 |
| Q-183 | Release sign-off evidence | Automated scoped Must checks plus representative manual E2E synthetic walkthrough with PO and necessary approved private controlled checks. Explicit PO sign-off, no real sending during validation. No new pilot period; 30 active-day cost review after release | CR-01/19/25/32 |

## Session 09 synthesis — accepted Q-184
- [MVP Acceptance Plan](MVP_ACCEPTANCE_PLAN.md): AC-01–AC-34 map all 34 groups, evidence, phases and mandatory/conditional gates; representative synthetic fixtures, sample/workload design, explicit release sign-off and acceptance record.
- [Risk Register](RISK_REGISTER.md): 18 qualitative risk records, impacts, likelihood hypotheses, responsible roles, mitigations, decision triggers and mapped previous F-01–F-10.
- Three distinct phases: approved pre-implementation Technical Validation, implemented release acceptance, 30 active-day post-release economics. No actual tests, account access, paid operations or implementation approved.
- Coverage threshold deliberately decided AFTER lawful baseline and before dependent implementation. Numeric AI model score or time reduction remains excluded. Candidate test samples/workloads and risk ratings are approved planning assumptions; actual validation scope subject to separate authorization and evidence, not measured facts.

Q-184 ACCEPTED: PO approved synthesis, acceptance plan and risk register. Session 09 closed; session 10 open. No execution authorization. 
