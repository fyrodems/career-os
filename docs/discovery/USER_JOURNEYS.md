# User journeys
Status: ACCEPTED — PO Q-033
Session 02 — User Experience & Workflows.
## J-001 Active job search
Trigger: user starts or resumes a search. Candidate flow: configure goals and preferences; discover and verify opportunities; evaluate fit; review recommendations; approve an opportunity for preparation; generate truthful tailored documents; review and explicitly authorize submission; track process; handle interviews, tasks and decisions; sign contract and close search.
## J-002 Between searches
Retain reusable career knowledge; pause active search workflow; support future reactivation.
## J-003 Exceptions
Candidate branches: unavailable or unverifiable listing; unknown hard constraint; missing evidence for a claim; duplicate opportunity; application rejection or withdrawal; paused search. Detailed behavior TBD.
## Open workflow choices
Q-014 search setup; Q-015 discovery cadence; Q-016 recommendation review; Q-017 preparation trigger; Q-018 application tracking. No interface, integration or automation implementation selected. All flows remain hypotheses pending PO approval.

## Accepted workflow decisions
- Support multiple search Career Missions with at most one active in MVP.
- Hybrid scheduled and on-demand opportunity discovery, subject to feasibility.
- Central inbox, daily digest and optional high-fit alerts.
- Prepare application documents only after user expresses interest in MVP.
- Hybrid assisted and manual recruitment tracking, subject to integration feasibility.
Overall journey approved in Q-033.

## Accepted exception and lifecycle decisions
- Reuse previous Career Mission settings with a brief freshness review.
- Show opportunities with unknown mandatory criteria with a warning; unknown is not a confirmed mismatch.
- Archive rejected opportunities and allow optional rejection reasons to improve recommendations.
- Separate document approval from explicit submission authorization.
- Support Career Mission start, pause, resume and completion.
Overall journey approved in Q-033.

## Further accepted exception rules
- Merge duplicate listings into one opportunity, retain links to all source listings in opportunity details, and prefer the employer website.
- Mark expired saved opportunities inactive, retain history and notify the user.
- Ask a short question about missing evidence and retain confirmed information for reuse; never fabricate claims.
- Stop new opportunity discovery when search is paused or completed while continuing to track ongoing recruitment processes.
Career Mission is the approved replacement for Campaign. Overall journey approved in Q-033.

## Final accepted workflow decisions
- Use Career Mission as the official term replacing Campaign.
- Separate inbox, saved, rejected and active recruitment views.
- Prefer employer source while displaying conflicting information and its sources.
- Show previously encountered opportunities again; recurrence cadence remains open.
- Approve user journeys and close session 02.
