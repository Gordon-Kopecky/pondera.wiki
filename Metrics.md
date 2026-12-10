# Metrics and Analytics

## Purpose

Pondera uses product metrics and analytics to evaluate user satisfaction, application engagement, adoption, retention, and overall effectiveness. These metrics help the development team identify areas for improvement and make data-driven decisions.

## HEART Framework

Pondera uses the HEART framework to evaluate the user experience across five categories.

| Category | Metric | Purpose |
|---|---|---|
| Happiness | Net Promoter Score (NPS) | Measures user satisfaction and willingness to recommend Pondera. |
| Engagement | Daily Active Users (DAU) | Measures how frequently users interact with the application. |
| Adoption | Registration Rate | Measures the percentage of potential users who successfully register. |
| Retention | User Retention Rate | Measures the percentage of users who return to the application. |
| Task Success | Task Creation Rate | Measures successful task creation within the application. |

## Metric Definitions

### Net Promoter Score (NPS)

Measures how likely users are to recommend Pondera on a scale from 0 to 10.

- Promoters: Scores of 9–10
- Passives: Scores of 7–8
- Detractors: Scores of 0–6

Formula:

NPS = Percentage of Promoters - Percentage of Detractors

### Daily Active Users (DAU)

Measures the number of unique users who actively interact with Pondera during a single day.

### Registration Rate

Measures the percentage of users who successfully complete the account registration process.

Formula:

Registration Rate = (Successful Registrations / Registration Attempts) × 100

### User Retention Rate

Measures the percentage of users who return to Pondera during a defined measurement period.

Formula:

Retention Rate = (Returning Users from Original Cohort / Original Cohort Size) × 100

### Task Creation Rate

Measures the percentage of task creation attempts that result in successful task creation.

Formula:

Task Creation Rate = (Successfully Created Tasks / Task Creation Attempts) × 100

## Metrics Collection

Pondera uses Firebase backend services and application data to support metric collection and analysis.

| Metric | Data Source |
|---|---|
| Net Promoter Score | Firestore nps_responses collection |
| Daily Active Users | Firebase Analytics |
| Registration Rate | Firebase Authentication and registration events |
| User Retention Rate | Firebase Analytics |
| Task Creation Rate | Firestore tasks collection and task creation events |

## NPS Database Structure

User satisfaction responses are stored in the Firestore nps_responses collection.

| Field | Data Type | Purpose |
|---|---|---|
| user_ref | Document Reference | Identifies the responding user. |
| score | Integer | Stores the user's NPS rating. |
| prompted_at | DateTime | Records when the survey was presented. |
| answered_at | DateTime | Records when the survey was answered. |
| source | String | Identifies the source of the survey. |

## Metrics Collection Results

Final metric values should be recorded following application testing and user feedback collection.

| Metric | Recorded Result |
|---|---|
| Net Promoter Score | Pending |
| Daily Active Users | Pending |
| Registration Rate | Pending |
| User Retention Rate | Pending |
| Task Creation Rate | Pending |

## Continuous Improvement

The development team uses collected metrics to identify usability issues, evaluate application features, prioritize improvements, and guide future development.

Metrics should be reviewed regularly to ensure Pondera continues to meet user needs and project objectives.

---

[Return to Home](Home)