# Database Schema

## Purpose

Pondera uses Cloud Firestore, a NoSQL document-based database provided by Firebase. The database stores user profiles, classes, projects, tasks, project messages, user satisfaction responses, and AI-generated task weight estimates.

Firestore document references are used to establish relationships between collections and support collaborative project management.

## Database Diagram

```mermaid
erDiagram
    users }o--o{ classes : participates_in
    users }o--o{ projects : belongs_to
    classes ||--o{ projects : associated_with
    projects ||--o{ tasks : contains
    projects ||--o{ project_messages : contains
    projects ||--o{ weightEstimates : contains
    users }o--o{ tasks : assigned_to
    users ||--o{ project_messages : sends
    users ||--o{ nps_responses : submits
    project_messages o|--o{ project_messages : replies_to
```

## Collections and Documents

| Collection | Description |
|---|---|
| users | Stores user profiles, account information, and roles. |
| classes | Stores academic classes, instructors, students, and enrollment information. |
| projects | Stores project details, membership, permissions, and assignment submissions. |
| tasks | Stores task assignments, completion status, AI weight estimates, and proof of completion. |
| project_messages | Stores project conversations, attachments, and message replies. |
| nps_responses | Stores Net Promoter Score survey responses. |
| weightEstimates | Project subcollection containing AI-generated workload estimation results. |

## Fields and Data Types

### 1. users

Stores profile information associated with application users.

| Field | Data Type |
|---|---|
| email | String |
| display_name | String |
| photo_url | Image Path |
| uid | String |
| created_time | DateTime |
| phone_number | String |
| role | String |
| bio | String |
| institution | String |
| major | String |

### 2. classes

Stores academic class information and relationships between students and instructors.

| Field | Data Type |
|---|---|
| name | String |
| course_code | String |
| description | String |
| instructor_refs | List of Document References (users) |
| student_refs | List of Document References (users) |
| join_code | String |
| created_at | DateTime |
| term | String |
| status | String |

### 3. nps_responses

Stores user feedback collected through Net Promoter Score surveys.

| Field | Data Type |
|---|---|
| user_ref | Document Reference (users) |
| score | Integer |
| prompted_at | DateTime |
| answered_at | DateTime |
| source | String |

### 4. project_messages

Supports project-specific messaging, file attachments, message deletion, and replies.

| Field | Data Type |
|---|---|
| project_ref | Document Reference (projects) |
| sender_ref | Document Reference (users) |
| sender_name | String |
| text | String |
| sent_at | DateTime |
| attachment_url | String |
| attachment_name | String |
| attachment_is_image | Boolean |
| sender_photo_url | String |
| deleted | Boolean |
| deleted_at | DateTime |
| reply_to_ref | Document Reference (project_messages) |

### 5. tasks

Stores task information, assigned users, deadlines, completion records, AI-generated workload estimates, and proof submissions.

| Field | Data Type |
|---|---|
| name | String |
| description | String |
| project_ref | Document Reference (projects) |
| assigned_user_refs | List of Document References (users) |
| status | String |
| created_by_ref | Document Reference (users) |
| created_at | DateTime |
| due_date | DateTime |
| completed_at | DateTime |
| ai_weight | Double |
| estimated_hours | Double |
| weight_reasoning | String |
| weight_override | Double |
| weight_overridden_by_ref | Document Reference (users) |
| weight_overridden_at | DateTime |
| completed_by_refs | List of Document References (users) |
| proof_attachments | List of Data (ProofAttachment) |
| proof_submissions | List of Data (ProofSubmission) |
| submitted_at | DateTime |
| estimated_weight | Double |
| estimated_weight_reasoning | String |
| estimated_criteria | List of Strings |
| estimated_at | DateTime |

### 6. projects

Stores project information, team membership, instructor relationships, permissions, assignment briefs, and final submissions.

| Field | Data Type |
|---|---|
| name | String |
| description | String |
| member_refs | List of Document References (users) |
| created_by_ref | Document Reference (users) |
| owner_ref | Document Reference (users) |
| class_ref | Document Reference (classes) |
| instructor_refs | List of Document References (users) |
| status | String |
| created_at | DateTime |
| updated_at | DateTime |
| due_date | DateTime |
| join_code | String |
| max_students | Integer |
| student_count | Integer |
| allow_student_task_creation | Boolean |
| member_names | JSON |
| member_photo_urls | JSON |
| final_submission_url | String |
| final_submission_mime_type | String |
| final_submission_name | String |
| final_submission_uploaded_at | DateTime |
| final_submission_uploaded_by_ref | Document Reference (users) |
| assignment_brief_url | String |
| assignment_brief_mime_type | String |
| assignment_brief_name | String |
| assignment_brief_uploaded_at | DateTime |
| assignment_brief_uploaded_by_ref | Document Reference (users) |

### 7. weightEstimates (Subcollection)

Stores AI-generated workload estimation results associated with individual projects.

Collection path:

`projects/{projectId}/weightEstimates/{estimateId}`

| Field | Data Type |
|---|---|
| status | String |
| confidence | String |
| flags | List of Strings |
| uncovered_requirements | List of Strings |
| uncovered_weight | Double |
| unassigned_weight | Double |
| imbalance_user_ids | List of Strings |
| used_description | Boolean |
| used_assignment_file | Boolean |
| task_count | Integer |
| created_at | DateTime |

## Collection Relationships

- Users are associated with classes through student_refs and instructor_refs.
- Projects reference their associated class through class_ref.
- Projects reference team members through member_refs.
- Tasks reference their associated project through project_ref.
- Tasks reference assigned users through assigned_user_refs.
- Project messages reference their associated project and sender.
- Messages can reference other messages through reply_to_ref.
- NPS responses reference the user who submitted the response.
- Weight estimates are stored as a subcollection within individual project documents.

## JSON Schema

The following JSON representation summarizes the Firestore collections and their field types. Firestore-specific types, including document references and timestamps, are represented using descriptive type names.

```json
{
  "users": {
    "email": "string",
    "display_name": "string",
    "photo_url": "image_path",
    "uid": "string",
    "created_time": "timestamp",
    "phone_number": "string",
    "role": "string",
    "bio": "string",
    "institution": "string",
    "major": "string"
  },
  "classes": {
    "name": "string",
    "course_code": "string",
    "description": "string",
    "instructor_refs": ["reference:users"],
    "student_refs": ["reference:users"],
    "join_code": "string",
    "created_at": "timestamp",
    "term": "string",
    "status": "string"
  },
  "nps_responses": {
    "user_ref": "reference:users",
    "score": "integer",
    "prompted_at": "timestamp",
    "answered_at": "timestamp",
    "source": "string"
  },
  "project_messages": {
    "project_ref": "reference:projects",
    "sender_ref": "reference:users",
    "sender_name": "string",
    "text": "string",
    "sent_at": "timestamp",
    "attachment_url": "string",
    "attachment_name": "string",
    "attachment_is_image": "boolean",
    "sender_photo_url": "string",
    "deleted": "boolean",
    "deleted_at": "timestamp",
    "reply_to_ref": "reference:project_messages"
  },
  "tasks": {
    "name": "string",
    "description": "string",
    "project_ref": "reference:projects",
    "assigned_user_refs": ["reference:users"],
    "status": "string",
    "created_by_ref": "reference:users",
    "created_at": "timestamp",
    "due_date": "timestamp",
    "completed_at": "timestamp",
    "ai_weight": "double",
    "estimated_hours": "double",
    "weight_reasoning": "string",
    "weight_override": "double",
    "weight_overridden_by_ref": "reference:users",
    "weight_overridden_at": "timestamp",
    "completed_by_refs": ["reference:users"],
    "proof_attachments": ["ProofAttachment"],
    "proof_submissions": ["ProofSubmission"],
    "submitted_at": "timestamp",
    "estimated_weight": "double",
    "estimated_weight_reasoning": "string",
    "estimated_criteria": ["string"],
    "estimated_at": "timestamp"
  },
  "projects": {
    "name": "string",
    "description": "string",
    "member_refs": ["reference:users"],
    "created_by_ref": "reference:users",
    "owner_ref": "reference:users",
    "class_ref": "reference:classes",
    "instructor_refs": ["reference:users"],
    "status": "string",
    "created_at": "timestamp",
    "updated_at": "timestamp",
    "due_date": "timestamp",
    "join_code": "string",
    "max_students": "integer",
    "student_count": "integer",
    "allow_student_task_creation": "boolean",
    "member_names": "json",
    "member_photo_urls": "json",
    "final_submission_url": "string",
    "final_submission_mime_type": "string",
    "final_submission_name": "string",
    "final_submission_uploaded_at": "timestamp",
    "final_submission_uploaded_by_ref": "reference:users",
    "assignment_brief_url": "string",
    "assignment_brief_mime_type": "string",
    "assignment_brief_name": "string",
    "assignment_brief_uploaded_at": "timestamp",
    "assignment_brief_uploaded_by_ref": "reference:users"
  },
  "projects/{projectId}/weightEstimates": {
    "status": "string",
    "confidence": "string",
    "flags": ["string"],
    "uncovered_requirements": ["string"],
    "uncovered_weight": "double",
    "unassigned_weight": "double",
    "imbalance_user_ids": ["string"],
    "used_description": "boolean",
    "used_assignment_file": "boolean",
    "task_count": "integer",
    "created_at": "timestamp"
  }
}
```

## Database Management

The database schema is managed through FlutterFlow and Firebase. Developers should maintain consistent field names, data types, and document references when modifying collections.

Changes to the database structure should be reflected in application queries, backend actions, security rules, and developer documentation.

---

[Return to Home](Home)