# engpulse

Measures whether AI coding tools are improving engineering delivery, not just whether people use them.

**Status:** v0, design stage. Target: v0.1, Feb 2027.

## Problem

Companies pay per seat for AI coding tools, then report success with usage numbers: adoption rate, suggestion acceptance rate, "% of code written by AI". These are activity metrics. They don't show whether the team ships faster, breaks more, or just types more.

The evidence that does exist is messy:

- **Perception and measurement disagree.** In METR's 2025 randomised trial, experienced developers expected AI to make them faster and believed afterwards that it had. Measured, they took 19% longer.
- **System effects cut both ways.** DORA's 2025 report links AI adoption to higher delivery throughput *and* higher instability.
- **Naive comparisons are confounded.** Early adopters are often more senior, or use AI on easier tasks. "Adopters are 30% faster" may say nothing about the tool.

Engineering leaders need to answer "is this worth what we pay?" with their own data, at team level, with the caveats visible.

## Goals (v0.1)

1. **Ingest** GitHub (PRs, reviews, commits, deployments) and Jira (issues, incidents) into Postgres.
2. **DORA metrics**: change lead time, deployment frequency, change failure rate, failed deployment recovery time, deployment rework rate.
3. **PR flow metrics**: time to first review, review rounds, PR size, cycle time.
4. **AI-assisted PR attribution** from explicit signals (commit trailers such as `Co-Authored-By`, PR labels, bot authors), with a confidence level per PR. No guessing from code style.
5. **Confounder-aware comparison**: AI-assisted vs other work, controlling for PR size, repo, author tenure, work type and time period, plus a before/after baseline for the same team.
6. **ROI model**: tool cost vs time saved and rework added, with every assumption visible and editable.
7. **Dashboard** of team-level trends.
8. **evalsmith integration**: import evalsmith JSON reports so the quality of AI features sits next to delivery metrics.

## Non-goals

- **Not proof of causation.** It reduces obvious confounding; it doesn't prove AI caused a change. The dashboard says so.
- **Not a survey tool.** Developer-experience data (SPACE satisfaction, flow) is out of scope for v0.1.
- **Not real-time.** Daily batch is enough for trend data.
- **Not multi-tenant SaaS.** Self-hosted, one organisation.
- **Not every source on day one.** GitHub and Jira only. No GitLab, Linear or IDE telemetry in v0.1.
