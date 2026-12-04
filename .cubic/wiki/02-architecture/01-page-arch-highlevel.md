---
title: "High-Level Architecture"
wiki_page_id: "page-arch-highlevel"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
- [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md)
- [odoo/addons/base/data/ir_module_module.xml](odoo/addons/base/data/ir_module_module.xml)
- [addons/project/data/project_demo.xml](addons/project/data/project_demo.xml)
</details>

# High-Level Architecture

The Odoo system utilizes a modular architecture where functional components reside in standalone packages called addons. This design separates core framework logic from business applications, allowing developers to extend or modify behavior through inheritance and modular dependency management.

Sources: [skills/odoo-guidelines/SKILL.md:1-10](skills/odoo-guidelines/SKILL.md#L1-L10), [odoo/addons/base/data/ir_module_module.xml](odoo/addons/base/data/ir_module_module.xml)

## Modular Component Structure

Odoo applications follow a strict directory and metadata structure. Every addon includes a `__manifest__.py` file that defines its identity, dependencies, and data files.

### Addon Categories and Metadata
Modules are categorized into application types such as Accounting, Project, or Human Resources. The framework uses these categories to organize the user interface and manage installation flows. Application metadata defines whether a module is a base application or an extension of existing features.

Sources: [odoo/addons/base/data/ir_module_module.xml:3-50](odoo/addons/base/data/ir_module_module.xml#L3-L50), [addons/api_doc/__manifest__.py:1-15](addons/api_doc/__manifest__.py#L1-L15)

### Dependency Management
Modules declare dependencies in their manifests. The framework ensures that parent modules load before children. This allows child modules to inherit and override Python models, XML views, and JavaScript components.

Sources: [addons/api_doc/__manifest__.py:16](addons/api_doc/__manifest__.py#L16), [skills/odoo-review/SKILL.md:70-85](skills/odoo-review/SKILL.md#L70-L85)

```mermaid
flowchart TD
    Base[Base Module] --> Project[Project Module]
    Base --> Web[Web Framework]
    Project --> Project_Task[Project Task Extensions]
    Web --> API_Doc[API Documentation]
    API_Doc -.->|Depends on| Web
```

The diagram shows the hierarchical dependency structure where specialized modules build upon base framework and application modules.
Sources: [addons/api_doc/__manifest__.py:16](addons/api_doc/__manifest__.py#L16), [odoo/addons/base/data/ir_module_module.xml](odoo/addons/base/data/ir_module_module.xml)

## Data and Presentation Layers

The architecture distinguishes between backend logic, data persistence, and the frontend presentation layer.

### Data Persistence Layer
Odoo uses XML files to initialize and update database records. These files define everything from security groups and menu items to demo data and report templates. The `noupdate` attribute protects specific records from being overwritten during module updates.

Sources: [addons/project/data/project_demo.xml:1-10](addons/project/data/project_demo.xml#L1-L10), [skills/odoo-guidelines/SKILL.md:40-42](skills/odoo-guidelines/SKILL.md#L40-L42)

### Frontend Architecture
The frontend is split into two primary environments:
*  **Static Assets**: JavaScript (Owl framework), SCSS, and static XML templates reside in the `static/` directory.
*  **Server-Side Templates**: QWeb templates define the structure of web pages and PDF reports, often utilizing Bootstrap for styling.

Sources: [skills/odoo-web-guidelines/SKILL.md:1-15](skills/odoo-web-guidelines/SKILL.md#L1-L15), [skills/odoo-guidelines/SKILL.md:10-15](skills/odoo-guidelines/SKILL.md#L10-L15)

| Component | Technology | Responsibility |
| :--- | :--- | :--- |
| **Logic Layer** | Python / ORM | Database interactions, business rules, and API routes. |
| **View Layer** | XML / QWeb | Defining UI structure, forms, and lists. |
| **Web Layer** | JS / Owl / SCSS | Client-side interactivity and visual styling. |
| **Data Layer** | PostgreSQL / XML | Initializing records and persistent storage. |

Sources: [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md), [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)

## Development and Integration Workflows

The architectural integrity is maintained through strict coding standards and automated documentation systems.

### Git and Review Process
The architecture supports a "Why-first" development philosophy. Commits are tagged by their impact (e.g., `[FIX]`, `[IMP]`, `[REF]`) to ensure clear traceability. Code reviews validate changes against both framework rules and security guidelines.

Sources: [skills/odoo-git/SKILL.md:10-40](skills/odoo-git/SKILL.md#L10-L40), [skills/odoo-review/SKILL.md:10-30](skills/odoo-review/SKILL.md#L10-L30)

### Dynamic Documentation
The system includes a self-documenting API layer. The `api_doc` module scans the database to list available models, fields, and methods. It provides a playground for developers to test HTTP calls directly against the live environment.

Sources: [addons/api_doc/__manifest__.py:4-10](addons/api_doc/__manifest__.py#L4-L10)

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as Git Repository
    participant Review as Reviewer
    participant DB as System DB
    Dev->>Git: Push tagged commit [TAG]
    Git->>Review: Trigger code review
    Review->>Dev: Feedback based on guidelines
    Dev->>DB: Deploy validated module
    DB->>DB: Load XML data & models
```

This diagram illustrates the lifecycle of a code change from contribution to database integration.
Sources: [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md), [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)

## Summary
The Odoo architecture is a modular ecosystem where the framework provides core services like an ORM and a web server, while addons provide specific business logic. By enforcing strict file structures and dependency rules, the system maintains scalability and allows for extensive customization without modifying the core source code.

Sources: [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md), [odoo/addons/base/data/ir_module_module.xml](odoo/addons/base/data/ir_module_module.xml)
