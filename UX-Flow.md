# User Experience (UX) Flow

## Purpose

Pondera's user experience is designed to provide a clean, intuitive, and accessible interface that allows users to efficiently manage projects, complete tasks, and communicate with team members.

## App Screen Flow

After sign-in, **Projects** lists classes and projects. Opening a project brings up **Board**, which summarizes that project. In the [Flutter navigation code](https://github.com/Gordon-Kopecky/pondera/blob/main/src/lib/main.dart), these tabs are named `ProjectBoard` and `ProjectDashboard`, respectively.

```mermaid
flowchart TD
    A[Authentication Portal] --> B[Sign In]
    A --> C[Create Account]
    B --> D[Projects]
    C --> D
    D --> E[Create or join a project]
    E --> F[Board]
    D -->|Open a project| F
    F --> G[Tasks]
    G --> H[New Task]
    G --> I[Weight Estimate]
    F --> J[Chat]
    J --> K[Team Chat]
    F --> L[Team]
    L -->|View Evidence| M[Contribution Report]
    F -->|View Latest Report| M
    D --> N[Settings]
    N --> O[Edit Profile]
```

## Screen Descriptions

| Tab | Flutter page | What it shows |
| --- | --- | --- |
| Projects | `ProjectBoard` | Classes, projects and options to create or join a group. |
| Board | `ProjectDashboard` | The selected project's effort chart, members, tasks, brief and final submission. |
| Tasks | `TaskList` | Project tasks and controls for creating tasks and estimating weights. |
| Chat | `Chats` | Project conversations. Selecting a conversation opens `TeamChat`. |
| Team | `TeamAnalytics` | Members' contributions and access to supporting evidence. |

## Wireframes and Screen Designs

These sketches show the main controls and content areas in the [exported screens](https://github.com/Gordon-Kopecky/pondera/blob/main/src/lib/index.dart). Brackets indicate actions. The accompanying images come from the [Pondera user guide and website](https://ponderaapp.github.io/guide.html). Available actions depend on the user's role and the selected project.

### Authentication Portal

```text
              Pondera
     [Sign In]   [Create Account]

Sign In              Create Account
Email                Name
Password             Email
[Forgot Password?]   Password
                     Confirm Password
                     Choose your role
[Sign In]            [Create Account]
```

The tabs show one form at a time. A new account uses the Student or Administrator role.

### Project Board

```text
Projects                         [Settings]
My Classes                    [Join Class]
  Class list
My Projects
  Project list
        [Create / Join Project]
-------------------------------------------
Projects    Board    Tasks    Chat    Team
```

<img src="https://ponderaapp.github.io/assets/guide-projects.webp" alt="Student view of classes and projects" width="240">

### Project Dashboard

```text
Project name                     [Settings]
Project Summary
  Effort Distribution     Member shares
  Tasks        Members        Tasks left
Assignment Brief
  [Upload assignment file]
Team Members
Tasks To Do                [Add New Task]
Final Submission
  [Upload Submission] [Analyze Contributions]
  [View Latest Report]
```

<img src="https://ponderaapp.github.io/assets/board.webp" alt="Board showing the selected project's summary" width="240"> <img src="https://ponderaapp.github.io/assets/guide-submission.webp" alt="Final submission controls" width="240">

### Task Management

```text
Task List                     [New Task]
  Task rows
[Estimate weights] [View latest estimate]

New Task
  Name and description
  Due date
  Teammate selection

Weight Estimate
  Projected share of assigned work
  Task weights and flags
  [Re-run estimate]
```

<img src="https://ponderaapp.github.io/assets/tasks.webp" alt="Task list for the current project" width="240"> <img src="https://ponderaapp.github.io/assets/guide-new-task.webp" alt="New task form with teammate selection" width="240">

### Team Management

```text
Analytics
  Effort Distribution
  Member Contributions
    Member name and completed tasks
  [View Evidence]

Contribution Report
  Contribution Shares
  Completed Tasks
  Flags
  [Override weight]   Administrator
```

The estimate describes assigned work. The contribution report describes completed work and lets an administrator review or override a weight.

<img src="https://ponderaapp.github.io/assets/team.webp" alt="Team analytics and member contributions" width="240"> <img src="https://ponderaapp.github.io/assets/report.webp" alt="Contribution report with completed tasks and flags" width="240">

### Project Messaging

```text
Chats                     Team Chat
Project name              Conversation
  Latest message            Sender and message
  Time                      Shared attachment
                          [+] Message Team [Send]
```

Select a project conversation in the inbox to open its message history. Only project members can send messages.

<img src="https://ponderaapp.github.io/assets/guide-chat.webp" alt="Message composer with attachment and send controls" width="240">

### Settings and profile

```text
Settings                  Edit Profile
Account                   Personal Information
  [Edit Profile]            Display Name
Notifications               Short Bio
  Push Notifications      Academic Details
  Task Updates              University / Institution
                            Major / Department
                          Account Details
                            Email Address and Role
                          [Save] [Deactivate Account]
```

### Meeting Management

The exported app has no dedicated meeting screen. The navigation diagram covers the screens available in the export.

## UI/UX Design Principles

- Consistent typography, colors, spacing, and visual components.
- Clear and intuitive navigation between application screens.
- Responsive layouts across supported devices.
- Accessible and readable interface elements.
- Visual feedback for user interactions and application actions.
- Organized presentation of project information and team responsibilities.

## User Experience Improvements

Throughout development, the team refined the application interface to improve usability, consistency, and navigation. Improvements included redesigned dashboards, improved task layouts, larger messaging bubbles, and more consistent spacing and typography.

---

[Return to Home](Home)