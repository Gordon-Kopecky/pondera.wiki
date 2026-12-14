# F. API Documentation
 
## Purpose
 
This page documents the APIs that Pondera uses: our own Cloud Functions and the external web API that they call. For each one it gives the endpoint, the request method, the request and response formats (with JSON schemas), and how authentication and API keys are handled.
 
Pondera's app does not call any external web APIs directly; the FlutterFlow project has no API Calls defined. All server-side logic lives in three **Firebase callable Cloud Functions**. Two of them call the **Google Gemini API** to power User Story 5, *AI-Weighted Contribution Tracking*.
 
| Item | Value |
| --- | --- |
| Firebase project | `pondera-305` |
| Region | `us-central1` |
| Runtime | Cloud Functions for Firebase (2nd gen), Node.js 24 |
| Libraries | `firebase-functions` ^7.0.0, `firebase-admin` ^13.6.0, `@google/genai` ^2.32.0 |
| External API | Google Gemini API, model `gemini-3.8-flash` |
| Base URL | `https://us-central1-pondera-305.cloudfunctions.net/` |
 
Everything else the app does (signing in, reading and writing projects, tasks and chat messages, uploading files, logging analytics events) goes through the Firebase SDKs that FlutterFlow generates. Those are covered in **D. Database Schema** and **G. Backend Services**.
 
---
 
## API Endpoints
 
| Endpoint | Method | Who can call it | Purpose |
| --- | --- | --- | --- |
| `estimateTaskWeights` | POST (callable) | Any member or instructor of the project | **Before** the project is finished, Gemini estimates how much each planned task will be worth, using the task list, the project description and (if uploaded) the assignment brief or rubric. Shows the group whether the planned work is split fairly. |
| `analyzeContributions` | POST (callable) | Any member or instructor of the project | **After** the final deliverable is uploaded, Gemini compares the completed tasks against the deliverable, gives each task a weight (its share of the deliverable's value), and calculates each student's contribution percentage. |
| `overrideTaskWeight` | POST (callable) | An instructor of the project **and** its class | Lets an instructor set or clear a manual weight for one task, then recalculates the latest contribution report. |
 
Full URLs:
 
```
https://us-central1-pondera-305.cloudfunctions.net/estimateTaskWeights
https://us-central1-pondera-305.cloudfunctions.net/analyzeContributions
https://us-central1-pondera-305.cloudfunctions.net/overrideTaskWeight
```
 
| Endpoint | Timeout | Memory | Uses the Gemini key |
| --- | --- | --- | --- |
| `estimateTaskWeights` | 180 s | 512 MiB | Yes |
| `analyzeContributions` | 180 s | 512 MiB | Yes |
| `overrideTaskWeight` | 60 s (default) | default | No |
 
---
 
## Request and Response Formats
 
### How a callable function is called
 
All three endpoints are Firebase **callable** functions (`onCall`). The app calls them through the Firebase SDK (`FirebaseFunctions.instance.httpsCallable('<name>').call({...})` in Dart), which builds the HTTP request for it. On the wire, every call looks like this:
 
**Request**
 
```http
POST /analyzeContributions HTTP/1.1
Host: us-central1-pondera-305.cloudfunctions.net
Authorization: Bearer <Firebase Auth ID token of the signed-in user>
Content-Type: application/json
 
{ "data": { "projectId": "AbC123..." } }
```
 
| Part | Required | Description |
| --- | --- | --- |
| `Authorization` header | Yes | `Bearer` + the signed-in user's Firebase ID token. The SDK adds it automatically. |
| `Content-Type` header | Yes | `application/json` |
| Body | Yes | A JSON object with one key, `data`, which holds the function's parameters (described per endpoint below). |
 
**Success response** (`200 OK`)
 
```json
{ "result": { ...the object the function returns... } }
```
 
**Error response** (non-200)
 
```json
{ "error": { "status": "PERMISSION_DENIED", "message": "You are not a member or instructor of this project." } }
```
 
In Dart, an error arrives as a `FirebaseFunctionsException` whose `code` is the lowercase form of `status` (for example `permission-denied`). The `message` strings are written for users, so the app can show them as they are.
 
---
 
### 1. `estimateTaskWeights`
 
Estimates each planned task's share of the project **before** the work is done. Tasks of any status are included, and assignees are **not** sent to Gemini.
 
**Parameters (`data`)**
 
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | Yes | Document ID of the project in `projects` |
 
**Request JSON schema**
 
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "EstimateTaskWeightsRequest",
  "description": "The data object sent to the estimateTaskWeights callable function",
  "type": "object",
  "properties": {
    "projectId": {
      "description": "Document ID of the project to estimate",
      "type": "string",
      "minLength": 1
    }
  },
  "required": ["projectId"]
}
```
 
**Response (`result`)**
 
| Field | Type | Description |
| --- | --- | --- |
| `status` | string | `complete`, or `low_confidence` when Gemini's confidence is low. A `low_confidence` estimate should be shown with a warning, not as final. |
| `confidence` | string | `low`, `medium` or `high`. High means a matching assignment brief or rubric was used; medium means only the project description was used. |
| `flags` | string[] | Gemini's warnings, such as vague, duplicated or oversized tasks |
| `uncoveredRequirements` | string[] | Parts of the expected deliverable that no task covers |
| `projectedShares` | object | `{ userId: percent }`: each assignee's projected share of the **assigned** work |
| `unassignedWeight` | number | Total weight of tasks with no assignee |
| `imbalanceUserIds` | string[] | Users far below or above an equal share (see *How shares are calculated*) |
 
**Response JSON schema**
 
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "EstimateTaskWeightsResponse",
  "description": "The result object returned by estimateTaskWeights",
  "type": "object",
  "properties": {
    "status": { "description": "Whether the estimate can be treated as reliable", "type": "string", "enum": ["complete", "low_confidence"] },
    "confidence": { "description": "Gemini's confidence in the estimate", "type": "string", "enum": ["low", "medium", "high"] },
    "flags": { "description": "Warnings about the task list", "type": "array", "items": { "type": "string" } },
    "uncoveredRequirements": { "description": "Requirements that no task covers", "type": "array", "items": { "type": "string" } },
    "projectedShares": {
      "description": "Projected percent of assigned work per user ID",
      "type": "object",
      "additionalProperties": { "type": "number", "minimum": 0, "maximum": 100 }
    },
    "unassignedWeight": { "description": "Weight of tasks nobody is assigned to", "type": "number", "minimum": 0, "maximum": 100 },
    "imbalanceUserIds": { "description": "User IDs flagged as unbalanced", "type": "array", "items": { "type": "string" } }
  },
  "required": ["status", "confidence", "flags", "uncoveredRequirements", "projectedShares", "unassignedWeight", "imbalanceUserIds"]
}
```
 
**Example**
 
```json
// request body
{ "data": { "projectId": "Xq4m9P2kTzR8vLw1aB0c" } }
 
// response body
{
  "result": {
    "status": "complete",
    "confidence": "high",
    "flags": ["\"Make slides\" is large enough that it should be split."],
    "uncoveredRequirements": ["Works Cited page"],
    "projectedShares": { "uid_A": 41.2, "uid_B": 33.5, "uid_C": 25.3 },
    "unassignedWeight": 6,
    "imbalanceUserIds": []
  }
}
```
 
**Firestore writes (side effects)**
 
- Each task: `estimated_weight`, `estimated_weight_reasoning`, `estimated_criteria`, `estimated_at`. The function never writes `ai_weight`.
- A new document in `projects/{projectId}/weightEstimates` (see *Documents written by the API*).
 
**Errors**
 
| Code | When |
| --- | --- |
| `unauthenticated` | The user is not signed in |
| `invalid-argument` | `projectId` is missing |
| `not-found` | The project doesn't exist |
| `permission-denied` | The user is not a member or instructor of the project |
| `failed-precondition` | The project has no tasks, or the assignment file is over 18 MB |
| `unavailable` | The assignment file couldn't be downloaded from Storage |
| `internal` | The Gemini call failed or returned invalid JSON |
 
---
 
### 2. `analyzeContributions`
 
Weights each **completed** task against the uploaded final deliverable and calculates each student's contribution percentage. Students are anonymized (`student_A`, `student_B`, ...) before anything is sent to Gemini.
 
**Preconditions:** the project has a final submission uploaded (`final_submission_url` and `final_submission_mime_type`: PDF, PNG or JPEG), and at least one task with status `completed`.
 
**Parameters (`data`)**
 
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | Yes | Document ID of the project in `projects` |
 
**Request JSON schema**
 
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "AnalyzeContributionsRequest",
  "description": "The data object sent to the analyzeContributions callable function",
  "type": "object",
  "properties": {
    "projectId": {
      "description": "Document ID of the project to analyze",
      "type": "string",
      "minLength": 1
    }
  },
  "required": ["projectId"]
}
```
 
**Response (`result`)**
 
The response has one of two shapes, depending on `status`.
 
| `status` | Meaning | Fields returned |
| --- | --- | --- |
| `complete` | Weights were saved to the tasks and shares were calculated | `shares`, `flags`, `imbalanceUserIds` |
| `needs_review` | Gemini's confidence was low, or more than 50% of the deliverable couldn't be matched to any task (usually the wrong file, or work that wasn't logged as tasks). The report is saved for review, and **task weights are not changed**. | `flags`, `unaccountedSections` |
 
**Response JSON schema**
 
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "AnalyzeContributionsResponse",
  "description": "The result object returned by analyzeContributions",
  "type": "object",
  "properties": {
    "status": { "description": "Outcome of the analysis", "type": "string", "enum": ["complete", "needs_review"] },
    "shares": {
      "description": "Contribution percent per user ID, with instructor overrides applied (complete only)",
      "type": "object",
      "additionalProperties": { "type": "number", "minimum": 0, "maximum": 100 }
    },
    "flags": { "description": "Gemini's warnings about the tasks or deliverable", "type": "array", "items": { "type": "string" } },
    "imbalanceUserIds": { "description": "User IDs flagged as unbalanced (complete only)", "type": "array", "items": { "type": "string" } },
    "unaccountedSections": { "description": "Parts of the deliverable no task accounts for (needs_review only)", "type": "array", "items": { "type": "string" } }
  },
  "required": ["status", "flags"],
  "oneOf": [
    { "properties": { "status": { "const": "complete" } }, "required": ["shares", "imbalanceUserIds"] },
    { "properties": { "status": { "const": "needs_review" } }, "required": ["unaccountedSections"] }
  ]
}
```
 
**Example**
 
```json
// request body
{ "data": { "projectId": "Xq4m9P2kTzR8vLw1aB0c" } }
 
// response body
{
  "result": {
    "status": "complete",
    "shares": { "uid_A": 38.4, "uid_B": 40.1, "uid_C": 21.5 },
    "flags": ["The task \"Upload final PDF\" is administrative and received no credit."],
    "imbalanceUserIds": []
  }
}
```
 
**Firestore writes (side effects)**
 
- On `complete` only, each analyzed task gets `ai_weight` and `weight_reasoning`. The function never touches `weight_override`.
- Every run adds a new document to `projects/{projectId}/contributionReports` (see *Documents written by the API*).
 
**Errors**
 
| Code | When |
| --- | --- |
| `unauthenticated` | The user is not signed in |
| `invalid-argument` | `projectId` is missing |
| `not-found` | The project doesn't exist |
| `permission-denied` | The user is not a member or instructor of the project |
| `failed-precondition` | No final submission uploaded, no completed tasks, or the submission is over 18 MB |
| `unavailable` | The submission couldn't be downloaded from Storage |
| `internal` | The Gemini call failed or returned invalid JSON |
 
---
 
### 3. `overrideTaskWeight`
 
Lets an instructor correct the AI's weight for one task, or clear a correction. Everything runs in a single Firestore transaction. If the project's latest contribution report is `complete`, its shares are recalculated with the override applied.
 
**Parameters (`data`)**
 
| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | Yes | Document ID of the task in `tasks` |
| `weight` | number or `null` | No | New weight from 0 to 100. Send `null` or leave it out to **clear** the override and go back to the AI weight. |
 
**Request JSON schema**
 
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OverrideTaskWeightRequest",
  "description": "The data object sent to the overrideTaskWeight callable function",
  "type": "object",
  "properties": {
    "taskId": {
      "description": "Document ID of the task whose weight is overridden",
      "type": "string",
      "minLength": 1
    },
    "weight": {
      "description": "Override weight from 0 to 100, or null to clear the override",
      "type": ["number", "null"],
      "minimum": 0,
      "maximum": 100
    }
  },
  "required": ["taskId"]
}
```
 
**Response (`result`)**
 
| Field | Type | Description |
| --- | --- | --- |
| `status` | string | Always `saved` |
| `shares` | object | Recalculated `{ userId: percent }`. Returned only if a `complete` report existed. |
| `imbalanceUserIds` | string[] | Recalculated imbalance list. Returned only if a `complete` report existed. |
 
**Response JSON schema**
 
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OverrideTaskWeightResponse",
  "description": "The result object returned by overrideTaskWeight",
  "type": "object",
  "properties": {
    "status": { "description": "The override was saved", "type": "string", "const": "saved" },
    "shares": {
      "description": "Recalculated contribution percent per user ID",
      "type": "object",
      "additionalProperties": { "type": "number", "minimum": 0, "maximum": 100 }
    },
    "imbalanceUserIds": { "description": "Recalculated unbalanced user IDs", "type": "array", "items": { "type": "string" } }
  },
  "required": ["status"]
}
```
 
**Example**
 
```json
// request body: set an override
{ "data": { "taskId": "t7Hk2sQ9", "weight": 25 } }
 
// request body: clear the override
{ "data": { "taskId": "t7Hk2sQ9", "weight": null } }
 
// response body
{ "result": { "status": "saved", "shares": { "uid_A": 35.0, "uid_B": 42.6, "uid_C": 22.4 }, "imbalanceUserIds": [] } }
```
 
**Firestore writes (side effects)**
 
- The task: `weight_override`, `weight_overridden_by_ref`, `weight_overridden_at` (all set to `null` when clearing).
- The latest `contributionReports` document, if its status is `complete`: `shares`, `imbalance_user_ids`, `ai_shares`, `has_overrides`, `weights_updated_at`, `weights_updated_by_ref`.
 
**Errors**
 
| Code | When |
| --- | --- |
| `unauthenticated` | The user is not signed in |
| `invalid-argument` | `taskId` is missing, or `weight` isn't a number from 0 to 100 |
| `not-found` | The task doesn't exist |
| `failed-precondition` | The task has no project, or no analysis has weighted the task yet (no `ai_weight`) |
| `permission-denied` | The user is not an instructor on **both** the project and its class |
 
---
 
### How shares are calculated
 
`analyzeContributions`, `overrideTaskWeight` and `estimateTaskWeights` all use the same `computeShares` function, so their numbers always agree:
 
1. Each task's weight is split equally among the people credited for it. For a finished analysis, that's the users in `completed_by_refs`, falling back to `assigned_user_refs` for older tasks. For an estimate, it's the assignees.
2. Each person's total is converted to a percentage of the sum of all totals, rounded to one decimal place.
3. A user is added to the imbalance list if their share is **below 40%** or **above 200%** of an equal share (100 ÷ number of contributors).
 
The weight used for each task is the instructor's `weight_override` if there is one, otherwise the AI's `ai_weight`. Reports also store `ai_shares`, calculated from the AI weights only, so overrides can be compared with the original analysis.
 
---
 
### Documents written by the API
 
The functions write these documents with the Admin SDK. Firestore rules make both subcollections **read-only** to clients: project members and instructors can read them, but no client can write them.
 
**`projects/{projectId}/contributionReports/{reportId}`**, written by `analyzeContributions` and updated by `overrideTaskWeight`
 
| Field | Type | Description |
| --- | --- | --- |
| `status` | String | `complete` or `needs_review` |
| `model` | String | Gemini model used |
| `confidence` | String | `low`, `medium` or `high` |
| `flags` | List<String> | Gemini's warnings |
| `unaccounted_sections` | List<String> | Parts of the deliverable no task accounts for |
| `unaccounted_weight` | Double | Share of the deliverable no task accounts for |
| `task_weights` | List<Map> | `{ taskId, weight, reasoning }` for each task, as returned by Gemini |
| `student_labels` | Map | `{ "student_A": userId, ... }`, so instructors can read the anonymized names in flags |
| `shares` | Map | `{ userId: percent }` with overrides applied (`complete` only) |
| `ai_shares` | Map | `{ userId: percent }` from AI weights only (`complete` only) |
| `has_overrides` | Boolean | Whether any override is applied (`complete` only) |
| `imbalance_user_ids` | List<String> | Unbalanced users (`complete` only) |
| `requested_by_ref` | Doc Reference (users) | Who ran the analysis |
| `created_at` | DateTime | Server timestamp |
| `weights_updated_at` | DateTime | Last override time (set by `overrideTaskWeight`) |
| `weights_updated_by_ref` | Doc Reference (users) | Instructor who made the last override |
 
**`projects/{projectId}/weightEstimates/{estimateId}`**, written by `estimateTaskWeights`
 
| Field | Type | Description |
| --- | --- | --- |
| `status` | String | `complete` or `low_confidence` |
| `model` | String | Gemini model used |
| `confidence` | String | `low`, `medium` or `high` |
| `flags` | List<String> | Gemini's warnings |
| `uncovered_requirements` | List<String> | Requirements no task covers |
| `uncovered_weight` | Double | Share of the deliverable no task covers |
| `unassigned_weight` | Double | Weight of tasks with no assignee |
| `task_weights` | List<Map> | `{ taskId, weight, reasoning, criteria }` for each task |
| `projected_shares` | Map | `{ userId: percent }` of assigned work |
| `imbalance_user_ids` | List<String> | Unbalanced users |
| `used_description` | Boolean | Whether a project description was available |
| `used_assignment_file` | Boolean | Whether an assignment brief or rubric was sent |
| `task_count` | Integer | Number of tasks in the project |
| `requested_by_ref` | Doc Reference (users) | Who ran the estimate |
| `created_at` | DateTime | Server timestamp |
 
---
 
## External API: Google Gemini
 
`estimateTaskWeights` and `analyzeContributions` call the Gemini API through Google's `@google/genai` SDK (`ai.models.generateContent`). The app itself never talks to Gemini.
 
| Setting | Value |
| --- | --- |
| Model | `gemini-3.8-flash` |
| Method | `generateContent` |
| Thinking | `thinkingConfig: { thinkingLevel: "medium" }`. Temperature is left at the default. |
| Output | Structured JSON (`responseMimeType: "application/json"` plus a `responseSchema`) |
| System prompt | `SYSTEM_PROMPT` in `contributionPrompt.js` (analysis) and `estimatePrompt.js` (estimate) |
| Files | The final submission or assignment brief is sent inline as base64 (`inlineData`). Limit: 18 MB (Gemini's request limit is about 20 MB). Allowed types: PDF, PNG, JPEG. |
| Testing | The prompts were tested in Google AI Studio: the analysis against 6 scenarios (`contribution_test_data.zip`), the estimate against 8 (`estimate_test_data.zip`, December 9, 2026). Any prompt change must be retested against all scenarios before deploying. |
 
**Request sent by `analyzeContributions`**: a JSON task list plus the deliverable file. Students appear only as labels.
 
```json
{
  "model": "gemini-3.8-flash",
  "contents": [{
    "role": "user",
    "parts": [
      { "text": "Tasks:\n[{ \"taskId\": \"t7Hk2sQ9\", \"name\": \"Write introduction\", \"description\": \"...\", \"estimatedHours\": 3, \"completedBy\": [\"student_A\"] }]" },
      { "inlineData": { "mimeType": "application/pdf", "data": "<base64 of the final submission>" } }
    ]
  }],
  "config": {
    "systemInstruction": "<SYSTEM_PROMPT>",
    "responseMimeType": "application/json",
    "responseSchema": "<SCHEMA below>",
    "thinkingConfig": { "thinkingLevel": "medium" }
  }
}
```
 
**Request sent by `estimateTaskWeights`**: the project name and description (each line is left out if empty), the task list **without assignees**, and the assignment brief if one was uploaded.
 
```text
Project name: Climate Policy Poster
Project description: ...
 
Tasks:
[{ "taskId": "t7Hk2sQ9", "name": "Research sources", "description": "...", "estimatedHours": 4 }]
```
 
**Gemini response schema: analysis** (`contributionPrompt.js`)
 
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "GeminiContributionReport",
  "description": "Structured output Gemini returns to analyzeContributions",
  "type": "object",
  "properties": {
    "tasks": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "taskId": { "description": "Task document ID", "type": "string" },
          "weight": { "description": "Share of the deliverable's value, 0-100", "type": "number" },
          "reasoning": { "description": "Cites the section, slide or element the task produced", "type": "string" }
        },
        "required": ["taskId", "weight", "reasoning"]
      }
    },
    "unaccountedSections": { "type": "array", "items": { "type": "string" } },
    "unaccountedWeight": { "description": "Value no task accounts for; task weights + this = 100", "type": "number" },
    "flags": { "type": "array", "items": { "type": "string" } },
    "confidence": { "type": "string", "enum": ["low", "medium", "high"] }
  },
  "required": ["tasks", "unaccountedSections", "unaccountedWeight", "flags", "confidence"]
}
```
 
A report is saved as `needs_review` (and task weights are left alone) when `confidence` is `low` or `unaccountedWeight` is over 50.
 
**Gemini response schema: estimate** (`estimatePrompt.js`)
 
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "GeminiWeightEstimate",
  "description": "Structured output Gemini returns to estimateTaskWeights",
  "type": "object",
  "properties": {
    "tasks": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "taskId": { "description": "Task document ID", "type": "string" },
          "weight": { "description": "Estimated share of the deliverable, 0-100", "type": "number" },
          "reasoning": { "type": "string" },
          "criteria": { "description": "Rubric or brief criteria the task addresses; empty if none was provided", "type": "array", "items": { "type": "string" } }
        },
        "required": ["taskId", "weight", "reasoning", "criteria"]
      }
    },
    "uncoveredRequirements": { "type": "array", "items": { "type": "string" } },
    "uncoveredWeight": { "description": "Share no task covers; task weights + this = 100", "type": "number" },
    "flags": { "type": "array", "items": { "type": "string" } },
    "confidence": { "type": "string", "enum": ["low", "medium", "high"] }
  },
  "required": ["tasks", "uncoveredRequirements", "uncoveredWeight", "flags", "confidence"]
}
```
 
Gemini occasionally misses the 100 total by a point, so `normalize()` rescales the weights to sum to exactly 100 and puts any rounding remainder on the largest task. Both functions also ignore any `taskId` that doesn't match a real task, in case the model invents one.
 
---
 
## Authentication
 
**Calling our functions (users)**
 
- Users sign in with **Firebase Authentication**. The enabled providers are Email/Password, Phone and Google.
- Every call carries the user's Firebase **ID token** in the `Authorization: Bearer` header. The FlutterFlow-generated Firebase SDK adds it automatically.
- `onCall` verifies the token before any of our code runs. Each function rejects calls without a valid user (`unauthenticated`).
- Each function then checks **authorization** against Firestore:
  - `estimateTaskWeights` and `analyzeContributions`: the caller must be in the project's `member_refs` or `instructor_refs`.
  - `overrideTaskWeight`: the caller must be in `instructor_refs` on **both** the project and its class. This is the same test as the `instructor()` Firestore security rule.
- The functions use the Firebase Admin SDK, which bypasses security rules. That is why they check permissions themselves.
 
**Protecting AI results from clients**
 
- Firestore rules don't allow clients to write `ai_weight`, `weight_reasoning`, `weight_override` or any `estimated_*` task field. They also can't create or edit `contributionReports` or `weightEstimates`. Only the Cloud Functions can write these, so a student can't edit their own contribution numbers.
 
**The Gemini API key**
 
- The key is stored in **Google Cloud Secret Manager** as the secret `GEMINI_API_KEY`. It's declared with `defineSecret("GEMINI_API_KEY")` and attached only to the two functions that need it (`secrets: [GEMINI_API_KEY]`). `overrideTaskWeight` doesn't have access to it.
- The key is never in the app, the FlutterFlow project or the GitHub repo. It's read at runtime with `GEMINI_API_KEY.value()`.
- To set or rotate it: `firebase functions:secrets:set GEMINI_API_KEY`, then redeploy the functions.
 
---
 
## Deployment
 
From the `functions` folder:
 
| Command | What it does |
| --- | --- |
| `npm run deploy` | Deploys all functions (`firebase deploy --only functions`) |
| `npm run deploy:estimate` | Deploys only `estimateTaskWeights` to `pondera-305` |
| `npm run serve` | Runs the functions in the local Firebase emulator |
| `npm run logs` | Shows function logs |
 
Source files: `index.js` (all three functions), `contributionPrompt.js` (analysis prompt and schema) and `estimatePrompt.js` (estimate prompt, schema, message builder and `normalize`).
 