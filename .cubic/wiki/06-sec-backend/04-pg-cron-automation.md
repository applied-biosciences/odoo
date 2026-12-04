---
title: "Automated Actions & Cron Jobs"
wiki_page_id: "pg-cron-automation"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [odoo/addons/base/views/ir_actions_views.xml](odoo/addons/base/views/ir_actions_views.xml)
- [addons/website_forum/data/forum_post_demo.xml](addons/website_forum/data/forum_post_demo.xml)
- [addons/project/data/project_demo.xml](addons/project/data/project_demo.xml)
- [odoo/addons/base/data/ir_module_module.xml](odoo/addons/base/data/ir_module_module.xml)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
</details>

# Automated Actions & Cron Jobs

Automated Actions and Cron Jobs (Scheduled Actions) provide the framework for executing Odoo logic automatically. Automation Rules trigger logic based on database events or specific dates on records, while Scheduled Actions execute tasks at predefined time intervals. Both systems rely on Server Actions to define the specific operations to perform, such as sending emails, updating fields, or executing Python code.

Sources: [addons/website_forum/data/forum_post_demo.xml:30-44](addons/website_forum/data/forum_post_demo.xml#L30-L44), [odoo/addons/base/views/ir_actions_views.xml:433-450](odoo/addons/base/views/ir_actions_views.xml#L433-L450)

## Automation Rules (Automation Rules)

Automation Rules (formerly Base Automation) execute logic when specific conditions are met within a document model. You define a related document model, a trigger condition, and the resulting action. Triggers include record creation, updates, and date-based events.

### Date-Based Triggers
You can configure rules to fire relative to a date field on a record. To fire a rule before a specific date, you must provide a negative value in the "Delay After Trigger Date" field. For example, a value of -35 fires the action 35 days before the target date.

Sources: [addons/website_forum/data/forum_post_demo.xml:32-38](addons/website_forum/data/forum_post_demo.xml#L32-L38)

### Components of an Automation Rule
| Component | Description |
| :--- | :--- |
| **Related Document Model** | The technical name of the model (e.g., `fleet.vehicle.log.contract`). |
| **Trigger Date** | The specific field on the model that determines when the rule executes. |
| **Delay** | The time offset (positive or negative) from the trigger date. |
| **Server Action** | The logic executed when the trigger fires. |

Sources: [addons/website_forum/data/forum_post_demo.xml:33-35](addons/website_forum/data/forum_post_demo.xml#L33-L35)

## Scheduled Actions (Cron Jobs)

Scheduled Actions (`ir.cron`) perform background tasks at regular intervals. These are used for system maintenance, recurring data processing, or periodic checks that are not tied to a specific user event.

### Configuration Parameters
You configure the execution frequency using the following fields:
*  **Interval Number**: The frequency count.
*  **Interval Unit**: The time measurement (Minutes, Hours, Days, Weeks, Months).
*  **Next Execution Date**: The exact timestamp for the next scheduled run.

Sources: [addons/website_forum/data/forum_post_demo.xml:43-44](addons/website_forum/data/forum_post_demo.xml#L43-L44)

### Execution Flow

```mermaid
graph TD
    A[Cron Scheduler] --> B{Execution Time Reached?}
    B -- No --> A
    B -- Yes --> C[Initialize Environment]
    C --> D[Execute Server Action]
    D --> E[Update Next Execution Date]
    E --> A
```

The Cron Scheduler checks the `ir.cron` table for jobs where the `nextcall` time is in the past. It then executes the linked logic and calculates the next run time based on the interval.

Sources: [addons/website_forum/data/forum_post_demo.xml:43-44](addons/website_forum/data/forum_post_demo.xml#L43-L44)

## Server Actions

Server Actions (`ir.actions.server`) define the actual work performed by an automation or cron job. They are modular and can be reused across different triggers.

### Action Types (`state`)
Server Actions support several execution modes:
*  **Execute Python Code**: Runs custom Python logic using available variables like `env`, `model`, `record`, and `records`.
*  **Create/Write Record**: Automatically generates a new record or updates fields on existing ones.
*  **Send Email**: Dispatches a message using Odoo's mail system.
*  **Add/Remove Followers**: Manages the subscription list for record chatter.
*  **Webhook**: Sends data to an external URL.

Sources: [odoo/addons/base/views/ir_actions_views.xml:486-530](odoo/addons/base/views/ir_actions_views.xml#L486-L530), [odoo/addons/base/views/ir_actions_views.xml:655-665](odoo/addons/base/views/ir_actions_views.xml#L655-L665)

### Python Code Context
When writing Python server actions, Odoo provides a standard environment context:

```python
# Available variables
# env: The Odoo Environment
# model: The model of the record
# record: The individual record being processed
# records: A recordset of all records in multi-mode
# time, datetime, dateutil, timezone: Standard libraries
```

Sources: [odoo/addons/base/views/ir_actions_views.xml:534-545](odoo/addons/base/views/ir_actions_views.xml#L534-L545)

## Task Recurrence Implementation

Specific modules, such as Project, implement automation through dedicated recurrence models. This allows end-users to manage automated record creation without accessing technical automation rules.

### Project Task Recurrence
Odoo uses `project.task.recurrence` to manage repeated task creation. You define a repeat unit (Week, Month) and a limit (Until date or Forever). This logic is often triggered by the cron system to generate the next task in the sequence.

Sources: [addons/project/data/project_demo.xml:492-500](addons/project/data/project_demo.xml#L492-L500)

```mermaid
sequenceDiagram
    participant C as Cron Job
    participant R as Recurrence Model
    participant T as Task Model
    C->>R: Find active recurrences
    R->>R: Calculate next creation date
    R->>T: Create new task copy
    T-->>R: Confirm creation
    R->>R: Update last execution date
```

This sequence shows how recurring task creation abstracts automation for non-technical users.

Sources: [addons/project/data/project_demo.xml:501-510](addons/project/data/project_demo.xml#L501-L510)

## Implementation Summary

| Feature | Trigger | Best Use Case |
| :--- | :--- | :--- |
| **Automation Rule** | Record CRUD or Specific Date | Alerts, state transitions, automatic validation. |
| **Scheduled Action** | Time Interval | Cleanup, daily reports, external sync. |
| **Server Action** | Triggered by others | Reusable logic components. |

Sources: [addons/website_forum/data/forum_post_demo.xml:30-44](addons/website_forum/data/forum_post_demo.xml#L30-L44), [odoo/addons/base/views/ir_actions_views.xml:735-745](odoo/addons/base/views/ir_actions_views.xml#L735-L745)
