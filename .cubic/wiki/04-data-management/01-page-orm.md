---
title: "Object-Relational Mapping (ORM)"
wiki_page_id: "page-orm"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-security/SKILL.md](skills/odoo-security/SKILL.md)
- [odoo/addons/test_base/__manifest__.py](odoo/addons/test_base/__manifest__.py)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
- [README.md](README.md)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)

</details>

# Object-Relational Mapping (ORM)

The Object-Relational Mapping (ORM) system serves as the primary interface for managing data and business logic within the application. It abstracts database interactions into Python objects, allowing developers to define data models, fields, and constraints through a high-level API. This abstraction handles recordsets, domains, and contexts to ensure consistent data handling across modules.

The ORM ensures that database operations adhere to defined security rules, access rights, and multi-company restrictions. It provides specialized mechanisms for computed fields, on-change triggers, and data validation while maintaining a clean separation between the database layer and the business logic layer.

## Core Concepts and Architecture

The ORM architecture centers on models that represent database tables. Developers interact with these models using recordsets rather than raw SQL.

### Recordsets and Domains
Recordsets represent a collection of records from the same model. The ORM uses domains (lists of criteria) to filter these collections and retrieve specific data. Developers use the `search` method to apply these domains.

```mermaid
flowchart TD
    A[Python Code] --> B[ORM Interface]
    B --> C{Recordset Operation}
    C --> D[Search/Read]
    C --> E[Create/Write]
    D --> F[Apply Domain Filters]
    F --> G[SQL Generation]
    G --> H[(Database)]
    E --> G
```

*The diagram shows the flow from high-level Python code through the ORM interface to the database.*

Sources: [skills/odoo-guidelines/SKILL.md:36](skills/odoo-guidelines/SKILL.md#L36), [skills/odoo-security/SKILL.md:109-114](skills/odoo-security/SKILL.md#L109-L114)

## Security and Access Control

The ORM enforces security at multiple levels to protect data integrity and privacy. It checks `ir.access` rows and record rules for every CRUD operation.

### Access Levels
*  **Model Level:** Governed by `ir.access.csv` to grant Read, Write, Create, or Delete permissions to specific groups.
*  **Field Level:** Restricts access to sensitive fields using the `groups` attribute.
*  **Record Level:** Applies dynamic domain filters (Record Rules) to restrict which records a user can see or modify based on conditions like company ownership.

| Security Pattern | Description | Recommendation |
| :--- | :--- | :--- |
| `sudo()` | Bypasses access control | Use only for narrow, intentional scopes. |
| `with_user()` | Switches execution context to a specific user | Use for background tasks or specific impersonation. |
| `raw SQL` | Bypasses the ORM entirely | Avoid unless the ORM cannot perform the task. |

Sources: [skills/odoo-security/SKILL.md:46-60](skills/odoo-security/SKILL.md#L46-L60), [skills/odoo-security/SKILL.md:120-135](skills/odoo-security/SKILL.md#L120-L135)

### Public vs Private Methods
By default, any public model method (not prefixed with `_`) is callable via RPC. Developers must prefix methods with `_` to keep them private or use `@api.private` to block external calls.

Sources: [skills/odoo-security/SKILL.md:92-100](skills/odoo-security/SKILL.md#L92-L100)

## Field Definitions and Logic

Fields define the data structure and behavioral logic of a model.

### Field Types and Attributes
The ORM supports various field types, including basic types (Integer, Char, Boolean) and relational types (Many2one, One2many, Many2many).

| Attribute | Function |
| :--- | :--- |
| `compute` | Defines a method to calculate the field value dynamically. |
| `related` | Pulls a value from a related record (sudo-computed by default). |
| `readonly` | Prevents user modification in the UI. |
| `groups` | Restricts field visibility to specific security groups. |

Sources: [skills/odoo-guidelines/SKILL.md:41](skills/odoo-guidelines/SKILL.md#L41), [skills/odoo-security/SKILL.md:73-82](skills/odoo-security/SKILL.md#L73-L82)

### Computed Fields and Constraints
Computed fields allow for dynamic data generation. The ORM tracks dependencies to recompute values only when necessary. Python constraints (`@api.constrains`) validate data before it is committed to the database.

```mermaid
sequenceDiagram
    participant User
    participant ORM
    participant Logic as "Model Logic"
    participant DB as "Database"

    User->>ORM: Write(values)
    ORM->>Logic: Trigger @api.onchange
    Logic-->>ORM: Updated values
    ORM->>Logic: Validate @api.constrains
    alt Valid
        ORM->>DB: UPDATE table
        DB-->>ORM: Success
        ORM-->>User: Result
    else Invalid
        ORM-->>User: ValidationError
    end
```

*Sequence of events during a data write operation including validation triggers.*

Sources: [skills/odoo-guidelines/SKILL.md:37](skills/odoo-guidelines/SKILL.md#L37), [skills/odoo-security/SKILL.md:65-71](skills/odoo-security/SKILL.md#L65-L71)

## Performance Conventions

To maintain system responsiveness, the ORM emphasizes batch processing.

1.  **Batch ORM Calls:** Avoid calling `create`, `write`, or `search` inside loops. Instead, collect data and perform one operation on a recordset.
2.  **Memory Management:** Use recordsets efficiently to avoid loading excessive data into memory.
3.  **SQL Optimization:** When raw SQL is required, use `odoo.tools.SQL` or parameters to prevent SQL injection.

Sources: [skills/odoo-guidelines/SKILL.md:48-49](skills/odoo-guidelines/SKILL.md#L48-L49), [skills/odoo-security/SKILL.md:102-108](skills/odoo-security/SKILL.md#L102-L108)

## Summary

The Odoo ORM provides a robust framework for business application development by abstracting complex database operations into a consistent Python API. It integrates security, data validation, and performance optimizations directly into the model layer. Developers should prioritize the use of ORM methods over raw SQL to ensure that access rights, translations, and multi-company logic remain in force across the entire project.

Sources: [README.md:11-20](README.md#L11-L20), [addons/api_doc/__manifest__.py:5-10](addons/api_doc/__manifest__.py#L5-L10)
