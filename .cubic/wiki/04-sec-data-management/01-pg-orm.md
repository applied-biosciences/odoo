---
title: "Object-Relational Mapping (ORM)"
wiki_page_id: "pg-orm"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-security/SKILL.md](skills/odoo-security/SKILL.md)
- [odoo/addons/test_base/__manifest__.py](odoo/addons/test_base/__manifest__.py)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
- [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)

</details>

# Object-Relational Mapping (ORM)

The Odoo Object-Relational Mapping (ORM) system manages the interaction between Python objects and the relational database. It automates database schema synchronization, record persistence, and access control enforcement. The ORM allows developers to define models as Python classes, which the system translates into database tables.

The ORM provides high-level APIs for CRUD (Create, Read, Update, Delete) operations, recordset management, and complex querying without requiring raw SQL. It incorporates security layers such as `ir.access` rows and record rules to ensure data integrity and restricted access based on user permissions.

## Core Architecture and Data Flow

The ORM follows a layered architecture where Python model definitions are transformed into database structures. Each model class represents a table, and each class attribute defined as a field represents a column.

```mermaid
flowchart TD
    subgraph Python_Layer[Python Layer]
        M[Model Class] --> F[Fields Definition]
        M --> Meth[Model Methods]
    end
    subgraph ORM_Engine[ORM Engine]
        V[Validation] --> AC[Access Control]
        AC --> QS[Query Serialization]
    end
    subgraph DB_Layer[Database Layer]
        T[(Database Tables)]
    end
    Python_Layer --> ORM_Engine
    ORM_Engine --> DB_Layer
    DB_Layer -- Recordsets --> Python_Layer
```

*This diagram shows the flow from high-level Python definitions through the ORM engine's security and validation layers to the final database persistence.*

Sources: [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md), [skills/odoo-security/SKILL.md](skills/odoo-security/SKILL.md)

## Model and Field Management

Models serve as the primary structural unit. Developers use specific attributes to define behavior, such as `_name`, `_inherit`, and field types.

### Field Definitions
Fields are declared as class attributes within a model. The ORM supports various field types, including basic types (Integer, Char, Boolean) and relational types (Many2one, One2many, Many2many). 

| Feature | Description |
| --- | --- |
| **Computes** | Fields whose values are calculated by a Python method rather than stored directly. |
| **Onchange** | Triggers that update the UI when a field value is modified by the user. |
| **Constraints** | Python or SQL-level validations that prevent invalid data persistence. |
| **Related Fields** | Fields that take their value from a field on a related record. |

Sources: [skills/odoo-guidelines/SKILL.md:27-31](skills/odoo-guidelines/SKILL.md#L27-L31)

### Recordsets and Environments
Operations in the ORM are performed on recordsets—an ordered collection of records of the same model.
*  **Environment**: The environment (`env`) holds the database cursor, the current user, and the context.
*  **Sudo**: The `sudo()` method creates a new recordset with an environment using the superuser, bypassing access rights.
*  **Context**: A dictionary containing metadata such as timezones or language settings.

Sources: [skills/odoo-guidelines/SKILL.md:26](skills/odoo-guidelines/SKILL.md#L26), [skills/odoo-security/SKILL.md:68-80](skills/odoo-security/SKILL.md#L68-L80)

## Security and Access Control

The ORM enforces security at multiple levels. It prevents unauthorized access by checking user groups and record rules during every CRUD operation.

### Access Rights (`ir.access`)
Access rights define permissions for entire models based on user groups. They cover four operations:
1.  **Read** (r)
2.  **Write** (u - update)
3.  **Create** (c)
4.  **Unlink** (d - delete)

### Field-Level Security
The `groups` attribute on a field restricts its visibility and access. If a field has a `groups` attribute, the ORM removes it from views and raises an error if an unauthorized user attempts to read or write to it.

```mermaid
sequenceDiagram
    participant User
    participant ORM
    participant Security as "Security Layer"
    participant DB
    User->>ORM: search_read(domain)
    ORM->>Security: Validate User Permissions
    alt Unauthorized
        Security--x ORM: Access Denied
        ORM--x User: Raise AccessError
    else Authorized
        Security->>ORM: Apply Record Rules
        ORM->>DB: SELECT query
        DB-->>ORM: Data
        ORM-->>User: Recordset
    end
```

*This sequence diagram illustrates the mandatory security validation process performed by the ORM before executing database queries.*

Sources: [skills/odoo-security/SKILL.md:32-40](skills/odoo-security/SKILL.md#L32-L40), [skills/odoo-security/SKILL.md:46-50](skills/odoo-security/SKILL.md#L46-L50)

## Querying and SQL Interaction

The ORM provides methods like `search()`, `read_group()`, and `browse()` to interact with data. 

### Domain Injection Prevention
Domains are lists of criteria used to filter records. The ORM encourages using `fields.Domain` objects to combine filters safely. Direct concatenation of user-provided lists is discouraged as it allows domain injection, which could bypass security filters.

### Raw SQL Usage
Raw SQL is permitted only when the ORM cannot perform the required operation. Developers must use `cr.execute` with parameters or the `odoo.tools.SQL` wrapper to prevent SQL injection. Raw SQL bypasses access control and field invalidation.

Sources: [skills/odoo-security/SKILL.md:57-66](skills/odoo-security/SKILL.md#L57-L66), [skills/odoo-security/SKILL.md:89-94](skills/odoo-security/SKILL.md#L89-L94)

## Performance Conventions

Efficiency in the ORM is achieved through batching and avoiding redundant queries.

*  **Batch ORM Calls**: Operations like `create()` or `search()` should be called outside of loops to minimize round-trips to the database.
*  **Prefetching**: The ORM automatically fetches field values for all records in a recordset when one record is accessed.
*  **Indexes**: Essential for optimizing search performance on frequently filtered fields.

Sources: [skills/odoo-guidelines/SKILL.md:37-39](skills/odoo-guidelines/SKILL.md#L37-L39)

## Technical Summary

The Odoo ORM provides a secure and efficient abstraction over relational databases. By defining models in Python, developers leverage automatic schema management, integrated security, and recordset-based data handling. Key responsibilities include managing field computations, enforcing `ir.access` rights, and converting high-level domains into optimized SQL queries while protecting against common injection vulnerabilities.

Sources: [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md), [skills/odoo-security/SKILL.md](skills/odoo-security/SKILL.md), [odoo/addons/test_base/__manifest__.py](odoo/addons/test_base/__manifest__.py)
