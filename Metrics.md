# Metrics and Analytics

The [Pondera HEART framework](https://docs.google.com/presentation/d/1vgBvkiDAjPqFnG5Dpf4ZFunwNMeRDOiNp-27YUF3K-s/edit?usp=sharing) defines 15 measures. The results below use Team 13's December 2026 reports. Weekly activity covers December 14–20. Account, membership and submission totals are cumulative.

**Not measured** means the available data cannot supply the requested value. A zero means the team observed no qualifying activity in the stated period.

## Happiness

| Metric | Result | Source and calculation |
| --- | --- | --- |
| In-app Net Promoter Score | **+75** | Firestore recorded 12 answers to 23 prompts. Nine promoters, three passives and zero detractors give 9/12 × 100 − 0/12 × 100 = 75. The 11 unanswered prompts are excluded. |
| Average satisfaction | Not measured | Average the responses to a 1–5 satisfaction question. The available experience survey used a different scale. |
| Satisfaction with AI weighting | Not measured | Divide respondents satisfied with the task weights by all who answered that question. The available survey did not ask it. |

The [in-app prompt](https://github.com/Gordon-Kopecky/pondera/blob/main/src/lib/components/nps_prompt_widget.dart) asks how likely users are to recommend the app. Scores of 9–10 count as promoters, 7–8 as passives and 6 or lower as detractors. The beta survey asked about overall experience and is separate from these responses.

## Engagement

| Metric | Result | Source and calculation |
| --- | --- | --- |
| Daily active users | **0 on December 20** | Firebase Analytics counts each active user once per day. The same report shows 11 active users over seven days and 31 over 30 days. |
| Tasks completed per weekly active user | **0** | Filter Firestore tasks by `completed_at` for December 14–20. No tasks were completed that week, so the average was 0/11. Across the full history, 51 of 74 tasks were complete. |
| Messages per weekly active user | **0** | Filter Firestore `project_messages` by `sent_at` for the same week. None of the 53 recorded messages fell in that period, giving 0/11. |

## Adoption

| Metric | Result | Source and calculation |
| --- | --- | --- |
| Registration rate | **75.9%** account-to-user ratio | 44 registered accounts divided by 58 Analytics users. Multiple devices can affect the user count. This comparison does not measure the percentage of sign-up attempts that succeeded. |
| Project adoption rate | **40.9%** | 18 of 44 registered users created or joined at least one project. Count each user once across project memberships. |
| Create New Project click-through rate | Not measured | Divide unique users who tapped Create New Project by unique dashboard viewers over the same interval. The available Analytics report lacks both user counts together. |

The earlier registration definition used successful sign-ups divided by sign-up attempts. The registration event report shows 14 taps from 9 users. Repeat taps and different reporting periods make those events unsuitable as the denominator for all 44 accounts.

## Retention

| Metric | Result | Source and calculation |
| --- | --- | --- |
| Day 7 retention | **About 2.5%** | The Firebase Analytics daily curve shows the share of new users active exactly seven days after first use. The week-one cohort figure of 10.3% covers any return during that week. |
| Day 30 retention | **0%** | Among users with 30 days of follow-up, none returned on day 30. The fourth-week cohort figure was 4.5%. |
| Users in multiple projects | **29.5%** | 13 of 44 registered users belonged to at least two distinct projects. Of the 18 users with any project, 5 belonged to exactly one. |

## Task success

| Metric | Result | Source and calculation |
| --- | --- | --- |
| Project creation success | Not measured | Divide successful project saves by creation attempts. Firestore contained 29 projects, but there was no matching attempt count. |
| Evidence submission success | **4 of 4 tracked taps reached a backend call** | Firebase Analytics recorded four submission taps and four backend calls from one user. The 100% ratio describes that step only. A confirmed save rate requires a successful upload outcome for each attempt. |
| Tasks with valid evidence | Not measured | Divide tasks with verified supporting evidence by total tasks. The available report records final submissions by project and does not establish validity for individual tasks. |

**Related project measure.** Nine of 29 projects had a saved final submission (31.0%). This counts projects with a file. It cannot establish how many tasks the file supports or whether its contents are valid.

**Earlier task creation measure.** The original wiki also defined successful task creations divided by task creation attempts. No attempt total was available. The 51 completed tasks out of 74 describe completion, a different measure.

## Metrics collection

Use Firebase Analytics and the [Firestore schema](Database-Schema) to distinguish user counts, event counts and saved records. For weekly averages, use the same dates for the Firestore timestamps and Analytics active users. The [collection plan](https://github.com/Gordon-Kopecky/pondera/blob/main/doc/METRICS.md) describes the intended tracking. The tables above identify which results could be calculated.

## NPS Database Structure

User satisfaction responses are stored in the Firestore nps_responses collection.

| Field | Data Type | Purpose |
|---|---|---|
| user_ref | Document Reference | Identifies the responding user. |
| score | Integer | Stores the user's NPS rating. |
| prompted_at | DateTime | Records when the survey was presented. |
| answered_at | DateTime | Records when the survey was answered. |
| source | String | Identifies the source of the survey. |

[Return to Home](Home)
