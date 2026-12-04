---
title: "High-Level Architecture"
wiki_page_id: "pg-high-level-architecture"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
- [odoo/addons/base/data/ir_module_module.xml](odoo/addons/base/data/ir_module_module.xml)
</details>

# High-Level Architecture

Odoo utilizes a modular, multi-tier architecture that separates business logic, data presentation, and web client behavior. The system manages business operations through specialized "addons" that extend a core framework, ensuring high levels of customization and scalability.

The architecture relies on a Python-based backend utilizing an Object-Relational Mapping (ORM) layer, an XML-based view system, and a JavaScript-driven web frontend powered by the Owl framework. This structure allows independent modules to interact through strictly defined inheritance and dependency rules.

Sources: [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md), [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)

## Modular Component Structure

Odoo applications consist of multiple modules (addons) that reside in specific directories. Each module defines its own data models, logic, and user interfaces. Modules manage their own lifecycle, including installation, updates, and uninstallation.

### Module Manifest and Metadata
Every module contains a `__manifest__.py` file. This file serves as the configuration entry point, defining the module name, description, dependencies, and data files to load.

Sources: [addons/api_doc/__manifest__.py:1-40](addons/api_doc/__manifest__.py#L1-L40), [skills/odoo-guidelines/SKILL.md:23](skills/odoo-guidelines/SKILL.md#L23)

| Component | Description |
| :--- | :--- |
| **Manifest** | Defines module metadata, dependencies, and asset bundles. |
| **Models** | Python classes that define the database schema and business logic. |
| **Views** | XML files defining how data appears in the UI (Forms, Lists, Kanban). |
| **Controllers** | Python methods decorated with `@route` for handling HTTP requests. |
| **Security** | Defines access rights (`ir.model.access.csv`) and record rules. |
| **Static Assets** | JavaScript (Owl), SCSS, and XML templates for the web client. |

Sources: [skills/odoo-guidelines/SKILL.md:21-40](skills/odoo-guidelines/SKILL.md#L21-L40)

## Data and Logic Layers

The architecture separates data management from execution logic. Models interact with the database via the ORM, preventing direct SQL execution in most scenarios to maintain security and performance.

### ORM and Business Logic
Python models define fields and methods. Logic is implemented through specific patterns:
*  **Computes**: Fields calculated based on other data.
*  **Onchanges**: Client-side triggers for UI updates.
*  **Constraints**: Validations enforced at the database or Python level.

Sources: [skills/odoo-guidelines/SKILL.md:26-30](skills/odoo-guidelines/SKILL.md#L26-L30)

### Logic Execution Flow
This diagram represents the typical flow of a request from the web client through the backend layers.

```mermaid
flowchart TD
    A[Web Browser] -->|HTTP Request| B[Web Controller]
    B -->|RPC Call| C[ORM Layer]
    C -->|SQL Query| D[PostgreSQL Database]
    D -->|Records| C
    C -->|Recordsets| B
    B -->|JSON/HTML| A
    
    subgraph "Addon Logic"
    C -.-> E[Computes/Constraints]
    E -.-> C
    end
```

The flow ensures that all data access passes through the ORM, allowing for consistent permission checks and cache management.
Sources: [skills/odoo-guidelines/SKILL.md:25-31](skills/odoo-guidelines/SKILL.md#L25-L31), [skills/odoo-review/SKILL.md:65-75](skills/odoo-review/SKILL.md#L65-L75)

## Web Client and Frontend

The frontend architecture separates library-style code (`static/lib/`) from the framework-specific implementation (`static/src/`). Odoo uses the Owl framework for building reactive components.

### UI Components
*  **Owl Templates**: XML-based templates used to render JavaScript components.
*  **Asset Bundles**: Collections of CSS and JS files managed via the manifest.
*  **SCSS**: Used for styling, following strict house rules to avoid patching existing CSS directly.

Sources: [skills/odoo-web-guidelines/SKILL.md:12-28](skills/odoo-web-guidelines/SKILL.md#L12-L28), [addons/api_doc/__manifest__.py:22-42](addons/api_doc/__manifest__.py#L22-L42)

### Frontend Component Interaction
This diagram illustrates the relationship between assets and the Owl component hierarchy.

```mermaid
graph TD
    subgraph "Asset Management"
    M[Manifest] -->|Defines| B[Asset Bundles]
    B -->|Includes| JS[JavaScript Code]
    B -->|Includes| TMP[Owl Templates]
    B -->|Includes| STY[SCSS/CSS]
    end

    subgraph "Owl Framework"
    JS -->|Logic| COMP[Components]
    TMP -->|Structure| COMP
    STY -->|Style| COMP
    end

    COMP -->|Render| DOM[Virtual DOM]
```

The system organizes files by feature rather than type to improve maintainability.
Sources: [skills/odoo-web-guidelines/SKILL.md:22-26](skills/odoo-web-guidelines/SKILL.md#L22-L26), [addons/api_doc/__manifest__.py:22-38](addons/api_doc/__manifest__.py#L22-L38)

## Extensibility and Inheritance

Odoo architecture is designed for "Vertical Extension." Modules do not modify existing code directly; instead, they inherit and override behavior.

### Inheritance Mechanisms
1.  **Model Inheritance**: Adding fields or overriding methods in existing Python classes.
2.  **View Inheritance**: Using XPath to inject or modify XML elements in existing views.
3.  **Cross-Module Contracts**: Modules communicate via shared context keys and data dictionaries.

Sources: [skills/odoo-guidelines/SKILL.md:33](skills/odoo-guidelines/SKILL.md#L33), [skills/odoo-review/SKILL.md:65-80](skills/odoo-review/SKILL.md#L65-L80)

## Dynamic API Documentation

The system includes a dynamic documentation system that inspects the database to generate API endpoints. This module lists models, fields, and methods available for external integration.

### Documentation Components
*  **Dynamic Generation**: Uses the active database schema to reflect real-time model states.
*  **Playground**: An HTTP-based interface to test methods.
*  **Language Examples**: Provides snippets for various programming languages to interact with the Odoo RPC.

Sources: [addons/api_doc/__manifest__.py:5-12](addons/api_doc/__manifest__.py#L5-L12)

## Summary

Odoo's high-level architecture centers on a modular addon system that enforces a strict separation between the Python-based ORM backend and the Owl-based JavaScript frontend. By utilizing manifest-driven dependency management and XPath-based view inheritance, the project maintains a core framework that remains stable while allowing extensive third-party modifications. Components communicate through standard protocols, while performance is optimized through batch ORM calls and managed asset bundles.
