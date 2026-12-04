---
title: "Automated Actions & Cron Jobs"
wiki_page_id: "page-cron-automation"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/website\_forum/data/forum\_post\_demo.xml](addons/website_forum/data/forum_post_demo.xml)
- [addons/project/data/project\_demo.xml](addons/project/data/project_demo.xml)
- [odoo/addons/base/data/ir\_module\_module.xml](odoo/addons/base/data/ir_module_module.xml)
- [addons/sale\_timesheet/data/sale\_service\_demo.xml](addons/sale_timesheet/data/sale_service_demo.xml)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
</details>

# Automated Actions & Cron Jobs

Automated Actions and Cron Jobs manage background logic and event-driven processes within the system. Automated Actions execute specific logic when records change or reach specific dates, while Cron Jobs (Scheduled Actions) run Python methods at defined time intervals. These systems integrate with Server Actions to perform complex operations like sending emails or updating records without manual intervention.

Sources: [addons/website\_forum/data/forum\_post\_demo.xml:42-54](addons/website\_forum/data/forum\_post\_demo.xml#L42-L54), [odoo/addons/base/data/ir\_module\_module.xml:86](odoo/addons/base/data/ir\_module\_module.xml#L86)

## Automation Rules (Automated Actions)

Automation Rules trigger system responses based on database events or time-based conditions. You define these rules to monitor specific document models and execute one or more Server Actions when conditions are met.

### Triggers and Conditions
Automation Rules require a defined trigger to activate. Triggers often rely on field changes or date fields within a model.

- **Related Document Model**: Specifies the database table the rule monitors, such as `fleet.vehicle.log.contract`.
- **Trigger Date**: Sets the rule to fire based on a date field, such as a contract expiration date.
- **Delay After Trigger Date**: Determines the timing relative to the trigger date. You use negative integers to fire the rule before the date occurs (e.g., -35 for 35 days before).

Sources: [addons/website\_forum/data/forum\_post\_demo.xml:44-47](addons/website\_forum/data/forum\_post\_demo.xml#L44-L47)

### Server Action Integration
Once a trigger condition is met, the Automation Rule executes an associated Server Action.

1. Create a Server Action and assign it to the same object model as the Automation Rule.
2. Select an Action Type, such as "Email".
3. Configure the content, utilizing placeholders like `[[object.name]]` to pull dynamic data from the record.
4. Link the Server Action to the "Rule" tab of the Automation Rule.

Sources: [addons/website\_forum/data/forum\_post\_demo.xml:49-51](addons/website\_forum/data/forum\_post\_demo.xml#L49-L51)

This flowchart represents the lifecycle of an Automation Rule execution:

```mermaid
flowchart TD
    A[Database Event or Date Reached] --> B{Check Filter Conditions}
    B -- Match --> C[Execute Server Action]
    B -- No Match --> D[End Process]
    C --> E[Action: Send Email / Update Field]
    E --> F[Log Success/Failure]
```

## Scheduled Actions (Cron Jobs)

Scheduled Actions, also known as Cron Jobs, handle repetitive background tasks that are not necessarily tied to a specific record change.

### Configuration Parameters
You configure Scheduled Actions with specific execution intervals to control system load and task frequency.

| Field | Description | Example |
| :--- | :--- | :--- |
| **Interval Number** | The frequency value of the action. | 1 |
| **Interval Unit** | The time measurement for the interval. | Minutes, Hours, Days |
| **Next Execution Date** | The timestamp for the system to run the job next. | 2023-10-27 10:00:00 |

Sources: [addons/website\_forum/data/forum\_post\_demo.xml:53-54](addons/website\_forum/data/forum\_post\_demo.xml#L53-L54)

### Scheduled Execution Flow
The system scheduler periodically checks for jobs where the "Next Execution Date" is in the past.

```mermaid
sequenceDiagram
    participant S as System Scheduler
    participant C as Cron Table
    participant P as Python Method
    S->>C: Search for due jobs (Next Execution < Now)
    C-->>S: Return job list
    loop For each Job
        S->>P: Call configured Python method
        P-->>S: Return result
        S->>C: Update Next Execution Date (Now + Interval)
    end
```

## Task Recurrence and Life-cycle Automation

The system supports specialized automation for task management and module initialization.

### Project Task Recurrence
The `project.task.recurrence` model automates the creation of repeating tasks. You define recurrence rules to maintain consistent workflows.

- **Repeat Units**: Defines the cycle, such as `week` or `month`.
- **Repeat Type**: Specifies the end condition, such as `until` a specific date or `forever`.

Sources: [addons/project/data/project\_demo.xml:538-542](addons/project/data/project\_demo.xml#L538-L542)

### Module Life-cycle Functions
Developers use automated function calls during module installation or updates to ensure correct system state. These are defined in XML data files using the `<function>` tag.

Sources: [addons/sale\_timesheet/data/sale\_service\_demo.xml:201-205](addons/sale\_timesheet/data/sale\_service\_demo.xml#L201-L205), [addons/website\_forum/data/forum\_post\_demo.xml:71-74](addons/website\_forum/data/forum\_post\_demo.xml#L71-L74)

## Performance Guidelines for Automated Jobs

Automated processes must follow performance conventions to avoid system degradation, especially when processing large datasets in the background.

- **Batch ORM Calls**: You must use batch operations (e.g., `search`, `write`) instead of calling ORM methods inside loops.
- **Recordsets**: Utilize recordset operations and domains to filter data efficiently before processing.
- **Performance Filtering**: Apply filters to query results to minimize memory usage during background execution.

Sources: [skills/odoo-guidelines/SKILL.md:1-25](skills/odoo-guidelines/SKILL.md#L1-L25)
