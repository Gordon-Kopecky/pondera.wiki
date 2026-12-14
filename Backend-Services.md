# Backend Services

## Purpose

Pondera utilizes Firebase as its primary backend infrastructure to support user authentication, database management, server-side functionality, application security, and analytics.

Firebase allows Pondera to maintain a cloud-based backend that supports real-time collaboration and scalable application development.

## Backend Services Overview

| Service | Purpose |
|---|---|
| Firebase Authentication | User registration and login |
| Cloud Firestore | Application data storage and real-time synchronization |
| Cloud Functions | Server-side application logic |
| Firestore Security Rules | Database access control and security |
| Firebase Analytics | Application usage and engagement tracking |
| Firebase Storage | File attachments and document storage |

## Authentication

Pondera uses Firebase Authentication to manage user accounts and secure access to the application.

### Authentication Features

- Email and password registration
- Email and password login
- User identity management
- Student and instructor roles
- Authenticated access to application features

Each registered user is associated with a document in the Firestore users collection. This document stores profile information, user identifiers, roles, and other account-related information.

Firebase Authentication establishes the user's identity, while database security rules control access to protected application data.

## Cloud Functions

Pondera uses three Cloud Functions for Firebase (2nd gen, Node.js 24, region `us-central1`) to power AI-weighted contribution tracking (User Story 5). They run on the server so that the Gemini API key and the contribution calculations stay out of the app, where users can't change them.

| Function | Trigger | What it does |
| --- | --- | --- |
| `estimateTaskWeights` | HTTPS callable, called from the app | Before a project is finished, sends the task list, project description and (optional) assignment brief or rubric to Gemini, which estimates each task's share of the work. Writes `estimated_*` fields to each task and a report to `projects/{id}/weightEstimates`. |
| `analyzeContributions` | HTTPS callable, called from the app | After the final submission is uploaded, sends the completed tasks (with students anonymized) and the submission to Gemini, which weights each task. Writes `ai_weight` and `weight_reasoning` to each task, calculates each student's contribution percentage, and saves a report to `projects/{id}/contributionReports`. |
| `overrideTaskWeight` | HTTPS callable, called from the app | Lets an instructor of the project's class set or clear a manual weight for one task, then recalculates the latest contribution report. |

**How they're secured:** callable functions verify the user's Firebase Auth ID token automatically, and each function checks that the caller is a project member or instructor (instructor only, for overrides). Firestore rules block clients from writing any weight fields or reports, so only these functions can change them.

**Code:** `index.js` contains all three functions. `contributionPrompt.js` and `estimatePrompt.js` hold the Gemini model setting (`gemini-3.8-flash`), the system prompts and the response schemas. Dependencies are `firebase-functions`, `firebase-admin` and `@google/genai`.

**API key:** the Gemini key is stored in Google Cloud Secret Manager as `GEMINI_API_KEY` and is available only to `estimateTaskWeights` and `analyzeContributions`. It's never in the app or the repo.

**Deployment:** from the `functions` folder, run `npm run deploy` (all functions) or `npm run deploy:estimate` (`estimateTaskWeights` only). Set or rotate the key with `firebase functions:secrets:set GEMINI_API_KEY`, then redeploy.

Request and response formats, error codes and JSON schemas for each function are on the API Documentation page.

[View API Documentation](API-Documentation)

## Database Security

Pondera uses Firestore security rules to control access to application data and prevent unauthorized database operations.

### Security Objectives

- Require authentication for protected application data.
- Restrict project information to authorized users.
- Control access to project-specific messages.
- Protect user information and project documents.
- Support appropriate student and instructor permissions.
- Prevent unauthorized database modifications.

Project membership is represented through document references stored in the projects collection. These references support membership-based access control.

Security rules are managed through Firebase Console under Firestore Database > Rules.

Developers should review and test security rules whenever database collections, permissions, or application functionality are modified.

## Metrics and Analytics

Pondera uses application metrics to evaluate user satisfaction, engagement, adoption, retention, and task success.

The HEART framework is used to organize these metrics.

| Metric | Collection Method |
|---|---|
| Net Promoter Score | Firestore nps_responses collection |
| Daily Active Users | Firebase Analytics |
| Registration Rate | Authentication and registration events |
| User Retention Rate | Firebase Analytics |
| Task Creation Rate | Task creation records and events |

Additional metric definitions and collection procedures are available in the Metrics documentation.

[View Metrics Documentation](Metrics)

## File Storage

Pondera's database supports file-related functionality, including:

- User profile images
- Project message attachments
- Assignment briefs
- Task completion evidence
- Final project submissions

Firestore stores associated file URLs, filenames, MIME types, upload timestamps, and uploader references where applicable.

Firebase Storage provides cloud-based file storage when configured for these features.

## A/B Testing

No specific A/B testing configurations are documented at this time.

Future development may utilize A/B testing to evaluate interface designs, navigation improvements, feature adoption, and user engagement.

## Remote Configuration

No specific Firebase Remote Config settings are documented at this time.

Remote Config may be considered in future development to manage application settings and feature configurations without requiring a complete application release.

## Development and Production Environments

Pondera utilizes separate development and production environments to support controlled application development and deployment.

The development environment allows developers to implement and test changes before introducing them into the production application.

GitHub version control, feature branches, pull requests, and merge workflows support this development process.

## Backend Maintenance

Developers maintaining Pondera should:

- Review Firebase Authentication configurations.
- Maintain and test Firestore security rules.
- Monitor database usage and application analytics.
- Review Cloud Function logs and execution errors.
- Maintain consistent database schemas.
- Protect API keys and sensitive credentials.
- Test backend changes before production deployment.
- Update developer documentation when backend configurations change.

---

[Return to Home](Home)