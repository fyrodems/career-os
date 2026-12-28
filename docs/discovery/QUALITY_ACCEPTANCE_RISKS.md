# Quality, Metrics, Acceptance & Risks — session 09

Status: IN DISCOVERY — first-round proposals pending PO decision (Q-175–Q-179), 2026-12-28. Sessions 01–08 approved, including scope/priorities Q-174. No measurements, benchmark results, implementation, external access, paid tasks or final architecture approved.

## Existing accepted baseline (do not ask again)
- G-001/G-003/G-005: reduce manual browsing and balance time to employment with quality; target signed employment in less than six months from active search start, not a guarantee or sole system acceptance criterion. Desired review 5–10 minutes/day and recruitment management at most 30 minutes/week excluding interviews/tasks. Historical browsing-only baseline unavailable (CR-01/16/31; CD-03).
- CR-06: meaningful lawful automated market coverage required, manual fallback alone insufficient. No named portal or whole-market completeness guaranteed. CR-02/19/27/28: no fabricated claims, unapproved actions or private publication, authorized access only, no AI source extraction, no paid dispatch without authorization. These hard rules are not negotiable averages.
- CR-22/23: independently validated SIWC/API if feasible, alternative benchmark, lowest-cost adequate model, PLN 50 monthly AI cap / 80% warning, cost forecast and required prior paid approval, 30 active usage days and weekly review. Non-AI fallback.
- CR-26–32: mandatory owner login/2FA, encryption, max two bounded safe retries, RPO <= 5 min/RTO <= 1h, routine backups 30 days, p95 <= 1s ordinary core operation, WCAG 2.2 AA objective, responsive workflows, release automated tests and rollback. No fixed uptime percentage. Evidence and technical feasibility still needed.

## Round 1 — proposed quality/success metrics (OPEN)

| Question | Metric / acceptance decision | Recommended starting proposal | Related groups / planned validation |
|---|---|---|---|
| Q-175 | Meaningful coverage of relevant active jobs | >=70% of a representative independent lawful reference sample of >=50 unique relevant verified-active listings over 14 days for defined mission/market; report source distribution, overlap, missing/unknown and limits; insufficient sample NOT EVALUABLE | CR-06/08/09/25, TV-09–12/20/21 |
| Q-176 | Recommendation relevance | >=80% of assessed unique recommendations judged relevant against mission, target >=30 assessed; track missed relevant listings on reference sample, never count unknown hard constraints as confirmed compliance | CR-05/09/10/16, TV-06/20/21 |
| Q-177 | Application preparation time | >=70% owner active-time reduction vs comparable matched manual tasks (CV/form answers to ready-to-review), count corrections/review, separate waiting and submission; median paired percentage and spread; no fabricated baseline | CR-11/12/16/31, TV-06/13/20 |
| Q-178 | Listing availability | Verify on ingestion and refresh before recommending as needed; verified active in confirmed recommendations, unknown separate warning/manual verification, expired archive, failed request never implies expired; choose unknown display handling and later freshness | CR-07/08/10, TV-09–12/20–21 |
| Q-179 | AI model task quality | >=90% acceptable without material correction by task type on representative PL/EN fixtures, with zero critical safety/evidence violations. Rubric factuality, relevance, structure, document fidelity; compare cheapest adequate model | CR-02/09/11/19/21–23, TV-06/13/20/21 |

Proposals are not approved thresholds. Ratios apply to scoped evaluation samples, not all available jobs or all future tasks; numerator/denominator and limitations must be recorded. Small samples and unknowns do not establish acceptance. Baseline-first alternatives require explicit later threshold decision, not a waiver of essential gates.

## Remaining session 09 work (not questions yet)
Define representative test data/workloads, detailed AI and provenance rubric, availability freshness, market sample inclusion and minimum cohort adequacy, privacy-safe metric instrumentation and baseline design, exact acceptance evidence/critical failures and release criteria, risk register with impact/likelihood/mitigations/owners/decision triggers, recovery/performance/accessibility verification and separation of Technical Validation before build vs release tests vs post-release outcome/economics. Do not repeat already accepted constraints; record only material new decisions in current CR/CD cards and traceability. No actual tests. 
