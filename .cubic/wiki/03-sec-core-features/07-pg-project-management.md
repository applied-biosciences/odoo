---
title: "Project Management"
wiki_page_id: "pg-project-management"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/project/README.md](addons/project/README.md)
- [addons/project/data/project_demo.xml](addons/project/data/project_demo.xml)
- [addons/project_todo/data/todo_template.xml](addons/project_todo/data/todo_template.xml)
- [addons/project/static/src/xml/project_task_kanban_examples.xml](addons/project/static/src/xml/project_task_kanban_examples.xml)
- [addons/project/populate/populate_demo.xml](addons/project/populate/populate_demo.xml)
- [addons/project/views/project_update_templates.xml](addons/project/views/project_update_templates.xml)
</details>

# Project Management

Odoo Project Management organizes team workflows through tasks, milestones, and collaborative tools. It allows users to track progress from high-level project statuses down to minute task details using Kanban, Gantt, and Calendar views. The system integrates with analytic accounts for financial tracking and timesheets for billing based on time and materials.

Sources: [addons/project/README.md:1-42](addons/project/README.md#L1-L42), [addons/project/data/project_demo.xml:135-140](addons/project/data/project_demo.xml#L135-L140)

## Core Components

### Projects and Tasks
The system centers on the `project.project` and `project.task` models. A project acts as a container for related work, while tasks represent specific units of labor. Tasks can contain subtasks to break down complex requirements. Every project can define its own unique stages (`project.task.type`), allowing teams to customize their specific workflow.

Sources: [addons/project/README.md:10-15](addons/project/README.md#L10-L15), [addons/project/populate/populate_demo.xml:102-132](addons/project/populate/populate_demo.xml#L102-L132)

### Hierarchy and Relationships
The following ER diagram illustrates the primary data relationships within the project module:

```mermaid
erDiagram
    PROJECT ||--o{ TASK : contains
    TASK ||--o{ SUBTASK : "parent_id"
    PROJECT ||--o{ MILESTONE : tracks
    TASK }o--o| MILESTONE : "milestone_id"
    PROJECT ||--o| ANALYTIC_ACCOUNT : "account_id"
    TASK }o--o{ PROJECT_TAGS : categorizes
    PROJECT ||--o{ PROJECT_UPDATE : "status reports"
```

The diagram shows how tasks link to projects and milestones, and how projects connect to financial tracking via analytic accounts.
Sources: [addons/project/populate/populate_demo.xml:34-118](addons/project/populate/populate_demo.xml#L34-L118), [addons/project/data/project_demo.xml:135-150](addons/project/data/project_demo.xml#L135-L150)

### Key Data Fields

| Component | Field | Type | Description |
| :--- | :--- | :--- | :--- |
| **Project** | `privacy_visibility` | Selection | Determines if visible to portal users, employees, or followers. |
| **Project** | `allow_milestones` | Boolean | Enables tracking of major project phases. |
| **Task** | `allocated_hours` | Float | The estimated time required to complete the task. |
| **Task** | `state` | Selection | Technical status (e.g., `01_in_progress`, `1_done`, `1_canceled`). |
| **Milestone** | `is_reached` | Boolean | Indicates if the milestone deadline has been met. |

Sources: [addons/project/populate/populate_demo.xml:46-118](addons/project/populate/populate_demo.xml#L46-L118)

## Workflow and Progress Tracking

### Project Stages
Projects progress through stages such as "New", "In Progress", and "Done". You can configure email templates on specific stages to automate notifications when a project moves.

Sources: [addons/project/data/project_demo.xml:107-111](addons/project/data/project_demo.xml#L107-L111), [addons/project/populate/populate_demo.xml:27-32](addons/project/populate/populate_demo.xml#L27-L32)

### Task Management
Tasks utilize a Kanban-based workflow. Users use visual indicators to signal task health and priority:
*  **Star icon**: Prioritizes important tasks.
*  **Green status**: Informs colleagues that a task is approved for the next stage.
*  **Warning (Orange) status**: Indicates a request for changes or a need for discussion.
*  **Hourglass icon**: Shows tasks waiting on dependencies.

Sources: [addons/project/static/src/xml/project_task_kanban_examples.xml:5-18](addons/project/static/src/xml/project_task_kanban_examples.xml#L5-L18)

### Task Dependency Flow
When you enable task dependencies, the system blocks specific tasks until their prerequisites are complete.

```mermaid
flowchart TD
    T1[Task A: Market Analysis] --> T2[Task B: Define Target Audience]
    T2 --> T3[Task C: Write Press Release]
    T2 --> T4[Task D: Design Visual Assets]
    T3 --> T5[Task E: Send Press Kit]
    T4 --> T6[Task F: Publish Landing Page]
    T5 --> T7[Final Review]
    T6 --> T7
```

The flowchart represents a standard dependency sequence where a task is unblocked once its "depend_on_ids" are marked complete.
Sources: [addons/project/data/project_demo.xml:225-275](addons/project/data/project_demo.xml#L225-L275)

## Personal Productivity: To-Dos
The `project_todo` feature provides a private workspace for individual users. To-Dos are essentially private tasks that are visible only to the creator and specified assignees.

*  **Conversion**: You can convert a private To-Do into a project task via the settings menu, which makes it visible to other project members.
*  **Shortcuts**: Users can streamline creation using keywords like `#tags`, `@user`, and `!` for priority levels (e.g., `!!!` for urgent).
*  **Organization**: To-Dos appear in the "My Tasks" pipeline within the Project application.

Sources: [addons/project_todo/data/todo_template.xml:106-160](addons/project_todo/data/todo_template.xml#L106-L160)

## Project Reporting and Updates
Project Managers use `project.update` records to provide status summaries. These updates track:
1.  **Status**: Categorized as `on_track`, `at_risk`, `off_track`, or `on_hold`.
2.  **Progress**: A percentage representing overall completion.
3.  **Milestones**: A checklist of reached and upcoming deadlines.

Sources: [addons/project/views/project_update_templates.xml:17-38](addons/project/views/project_update_templates.xml#L17-L38), [addons/project/populate/populate_demo.xml:134-140](addons/project/populate/populate_demo.xml#L134-L140)

## Conclusion
The Project Management system provides a scalable framework for task execution and monitoring. By combining customizable stages, task dependencies, and personal To-Do management, it supports both high-level project oversight and individual productivity. Integration with Odoo's analytic accounts ensures that operational progress remains aligned with financial goals.
