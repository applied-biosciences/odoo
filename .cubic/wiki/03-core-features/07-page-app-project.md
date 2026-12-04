---
title: "Project Management"
wiki_page_id: "page-app-project"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/project/README.md](addons/project/README.md)
- [addons/project/data/project_demo.xml](addons/project/data/project_demo.xml)
- [addons/project/populate/populate_demo.xml](addons/project/populate/populate_demo.xml)
- [addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js](addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js)
- [addons/project_todo/data/todo_template.xml](addons/project_todo/data/todo_template.xml)
- [addons/project/data/digest_data.xml](addons/project/data/digest_data.xml)
- [addons/sale_timesheet/data/sale_service_demo.xml](addons/sale_timesheet/data/sale_service_demo.xml)
</details>

# Project Management

Odoo Project Management provides a collaborative platform to track work from high-level objectives to individual task execution. The system organizes work through projects, stages, and tasks, supporting various methodologies including Agile, Scrum, and standard waterfall processes. Users manage deadlines via Kanban, Gantt, and Calendar views while integrating with other Odoo modules for billing and timesheet recording.

Sources: [addons/project/README.md:1-12](addons/project/README.md#L1-L12), [addons/project/populate/populate_demo.xml:36-52](addons/project/populate/populate_demo.xml#L36-L52)

## Core Components

The architecture centers on four primary entities: Projects, Tasks, Milestones, and Stages.

### Projects
A Project acts as the top-level container for work. It defines privacy settings, allowed features (like recurring tasks or milestones), and ownership. Projects can be templates for recurring workflows or active operational containers.

Key Project attributes include:
*  **Privacy Visibility**: Determines if a project is visible to all employees, only followers, or portal users (customers).
*  **Management**: Assigned to a specific user who oversees progress and resource allocation.
*  **Configuration**: Supports toggles for billable hours, task dependencies, and recurring tasks.

Sources: [addons/project/data/project_demo.xml:175-195](addons/project/data/project_demo.xml#L175-L195), [addons/project/populate/populate_demo.xml:36-52](addons/project/populate/populate_demo.xml#L36-L52)

### Tasks and Subtasks
Tasks represent specific units of work. They reside within projects but can also exist as private "To-dos" before being converted into formal project tasks.

```mermaid
graph TD
    Project[Project] --> Task1[Main Task]
    Project --> Task2[Main Task]
    Task1 --> Subtask1[Subtask A]
    Task1 --> Subtask2[Subtask B]
    Task2 --> Subtask3[Subtask C]
```

The diagram shows the hierarchical relationship between projects, main tasks, and their respective subtasks.
Sources: [addons/project/data/project_demo.xml:331-350](addons/project/data/project_demo.xml#L331-L350), [addons/project/populate/populate_demo.xml:85-115](addons/project/populate/populate_demo.xml#L85-L115)

### Milestones
Milestones mark significant achievements or phases within a project. They include specific deadlines and tracking for whether the target has been reached.

Sources: [addons/project/data/project_demo.xml:465-470](addons/project/data/project_demo.xml#L465-L470), [addons/project/populate/populate_demo.xml:77-83](addons/project/populate/populate_demo.xml#L77-L83)

## Workflow Management

Workflows are managed through a system of stages and states that track the lifecycle of a task.

### Task Stages and States
Stages are customizable per project, allowing different teams (e.g., Development vs. Marketing) to use specific pipelines. While stages define the "column" in a Kanban view, "States" provide granular progress tracking.

| State | Description |
| :--- | :--- |
| `01_in_progress` | Work is currently being performed. |
| `02_changes_requested` | Task requires modifications or discussion. |
| `03_approved` | Task is ready for the next stage or completion. |
| `04_waiting_normal` | Task is blocked by a dependency. |
| `1_done` | Work is complete. |
| `1_canceled` | Task is no longer required. |

Sources: [addons/project/populate/populate_demo.xml:94-100](addons/project/populate/populate_demo.xml#L94-L100), [addons/project/data/digest_data.xml:13-20](addons/project/data/digest_data.xml#L13-L20)

### Kanban Workflow Examples
The system provides predefined Kanban configurations for different industries:
*  **Agile Scrum**: Uses columns for Backlog, Sprint Backlog, and Sprint in Progress.
*  **Software Development**: Focuses on Backlog, Specifications, Development, and Tests.
*  **Digital Marketing**: Tracks Ideas, Researching, Writing, and Editing.

Sources: [addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js:14-60](addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js#L14-L60)

## Task Lifecycle and Automation

### Sequence Diagram: Task Creation and Assignment
Tasks can be created manually, via email integration, or through the conversion of private to-dos.

```mermaid
sequenceDiagram
    participant User
    participant Email as Email Gateway
    participant Project as Project Module
    participant Todo as To-do App

    User->>Project: Manual Creation
    Email->>Project: Incoming Email to project@alias.com
    Todo->>Project: Convert to Task
    Project->>Project: Apply default Stage
    Project->>User: Assign via @user keyword
```

The diagram illustrates the multiple entry points for task creation within the system.
Sources: [addons/project/data/digest_data.xml:26-31](addons/project/data/digest_data.xml#L26-L31), [addons/project_todo/data/todo_template.xml:161-168](addons/project_todo/data/todo_template.xml#L161-L168)

### Recurring Tasks
Users can configure tasks to repeat at set intervals (weeks or months). The system automatically generates new task instances based on the `project.task.recurrence` model configuration.

Sources: [addons/project/data/project_demo.xml:655-665](addons/project/data/project_demo.xml#L655-L665), [addons/project/populate/populate_demo.xml:125-132](addons/project/populate/populate_demo.xml#L125-L132)

## Technical Data Structure

### Core Model Fields
The following table summarizes the primary data fields used across project and task models as seen in the demo and populate definitions.

| Model | Field | Type | Description |
| :--- | :--- | :--- | :--- |
| `project.project` | `privacy_visibility` | Selection | portal, employees, or followers. |
| `project.project` | `allow_milestones` | Boolean | Enables milestone tracking for the project. |
| `project.task` | `allocated_hours` | Float | Estimated time for task completion. |
| `project.task` | `state` | Selection | Internal progress state (e.g., approved, blocked). |
| `project.task` | `priority` | Selection | 0 (Low) to 3 (Urgent). |
| `project.milestone` | `is_reached` | Boolean | Indicates if the milestone goal was achieved. |

Sources: [addons/project/populate/populate_demo.xml:36-115](addons/project/populate/populate_demo.xml#L36-L115), [addons/project/data/project_demo.xml:175-185](addons/project/data/project_demo.xml#L175-L185)

## Integrations

### Sales and Timesheets
Project management integrates with the Sales module to create billable projects. When a service product is sold, the system can automatically generate a project or a task. Timesheets recorded on these tasks link directly to the Sales Order Line (SOL) for invoicing.

Sources: [addons/sale_timesheet/data/sale_service_demo.xml:90-110](addons/sale_timesheet/data/sale_service_demo.xml#L90-L110), [addons/project/README.md:65-70](addons/project/README.md#L65-L70)

### Private To-dos
The To-do application allows users to manage a personal pipeline. These to-dos are technically "private tasks" that are not assigned to a project initially. Users can share them by adding assignees or move them to a formal project using the "Convert to Task" function.

Sources: [addons/project_todo/data/todo_template.xml:145-168](addons/project_todo/data/todo_template.xml#L145-L168), [addons/project/data/project_demo.xml:830-840](addons/project/data/project_demo.xml#L830-L840)

## Conclusion
The Project Management system facilitates end-to-end work tracking by combining flexible organizational structures (Projects/Tasks) with robust progress monitoring (Stages/States). Its ability to scale from simple personal to-dos to complex, billable client projects with subtask hierarchies and milestones makes it a central hub for organizational productivity.

Sources: [addons/project/README.md:1-10](addons/project/README.md#L1-L10), [addons/project/populate/populate_demo.xml:5-20](addons/project/populate/populate_demo.xml#L5-L20)
