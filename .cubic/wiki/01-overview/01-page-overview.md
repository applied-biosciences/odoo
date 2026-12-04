---
title: "Odoo Overview"
wiki_page_id: "page-overview"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
- [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md)
- [odoo/addons/base/data/ir_module_module.xml](odoo/addons/base/data/ir_module_module.xml)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
- [CONTRIBUTING.md](CONTRIBUTING.md)
</details>

# Odoo Overview

Odoo is a suite of web-based open-source business applications. It provides a modular environment where individual apps like CRM, Website Builder, eCommerce, and Project Management integrate into a full-featured Enterprise Resource Planning (ERP) system.

Sources: [README.md:1-24](README.md#L1-L24), [odoo/addons/base/data/ir_module_module.xml:4-210](odoo/addons/base/data/ir_module_module.xml#L4-L210)

## Core System Architecture

Odoo utilizes a modular architecture where functionality is partitioned into "addons." Each addon contains specific business logic, data models, and web components. The system enforces strict house rules for addon structure, including manifest files (`__manifest__.py`), Python/ORM models, and XML views.

### Addon Structure
An Odoo addon typically consists of:
*  **Static Assets**: JavaScript, Owl templates, and SCSS files located in the `static/` directory.
*  **Business Logic**: Python files for models, controllers, and tests.
*  **Data and Views**: XML files defining recordsets, actions, and user interface layouts.
*  **Manifest**: A `__manifest__.py` file describing the module, its dependencies, and data files.

Sources: [skills/odoo-guidelines/SKILL.md:14-43](skills/odoo-guidelines/SKILL.md#L14-L43), [skills/odoo-web-guidelines/SKILL.md:13-33](skills/odoo-web-guidelines/SKILL.md#L13-L33), [addons/api_doc/__manifest__.py:1-49](addons/api_doc/__manifest__.py#L1-L49)

### Module Categories
Odoo categorizes its applications to manage installation and organization within the system interface.

| Category | Primary Modules | Purpose |
| :--- | :--- | :--- |
| **Sales** | CRM, Point of Sale, Sign, Amazon Connector | Manage customer relations and transactions. |
| **Supply Chain** | Inventory, Manufacturing (MRP), Quality | Handle logistics and production flows. |
| **Accounting** | Accounting, Accountant | Financial tracking and reporting. |
| **Services** | Project, Timesheets, Helpdesk | Manage task-based work and support. |
| **Marketing** | Social Marketing, Marketing Automation | Campaign management and social engagement. |

Sources: [odoo/addons/base/data/ir_module_module.xml:4-210](odoo/addons/base/data/ir_module_module.xml#L4-L210), [README.md:9-20](README.md#L9-L20)

## Development Guidelines

The Odoo project maintains rigorous standards for code quality, naming conventions, and version control.

### Python and ORM Standards
Developers must follow specific patterns when interacting with the database:
*  **Batching**: Use batch ORM calls (e.g., `create`, `search`) inside loops to maintain performance.
*  **Naming**: Model and field names must follow specific layout rules.
*  **Extension**: Use methods and extension points for module overrides.
*  **Security**: Define access rights in `security/ir.access.csv` and use record rules to restrict data access.

Sources: [skills/odoo-guidelines/SKILL.md:14-43](skills/odoo-guidelines/SKILL.md#L14-L43)

### Web Framework Guidelines
The web framework leverages **Owl templates**, JavaScript, and SCSS. Key rules include:
*  **Organization**: Files must be organized by feature rather than type.
*  **Component Logic**: Avoid using getters for computed values in classes or components.
*  **Extension**: Avoid patching existing JavaScript code when extending behavior.

Sources: [skills/odoo-web-guidelines/SKILL.md:13-33](skills/odoo-web-guidelines/SKILL.md#L13-L33)

### Git and Commit Workflow
Commit messages must use a specific header format: `[TAG] scope: summary`.

```mermaid
flowchart TD
    A[Start Change] --> B{Bug or Feature?}
    B -- Bug --> C[Target Oldest Supported Stable]
    B -- Feature --> D[Target Master]
    C --> E[Apply TAG: FIX]
    D --> F[Apply TAG: IMP/ADD]
    E --> G[Write Why-First Body]
    F --> G
    G --> H[Add Reference Trailers]
    H --> I[Open Pull Request]
```

The diagram shows the workflow for selecting target branches and commit tags based on the nature of the code change.

Sources: [skills/odoo-git/SKILL.md:14-118](skills/odoo-git/SKILL.md#L14-L118)

| Tag | Usage |
| :--- | :--- |
| `[FIX]` | Bug fixes in stable or master branches. |
| `[IMP]` | Incremental improvements (default for master). |
| `[ADD]` | Introduction of a new module. |
| `[REF]` | Refactoring of existing features. |
| `[MOV]` | Moving code/files without content changes. |

Sources: [skills/odoo-git/SKILL.md:65-81](skills/odoo-git/SKILL.md#L65-L81)

## API and Documentation

Odoo provides dynamic API documentation generated from the database. This system allows developers to explore models, fields, and methods via a documentation page at the `/doc` URL.

### API Documentation Features
*  **Model Listing**: Automatically lists all active models and their metadata.
*  **Method Playground**: Provides an interface to run methods over HTTP.
*  **Code Examples**: Offers implementation examples in various programming languages.

Sources: [addons/api_doc/__manifest__.py:4-11](addons/api_doc/__manifest__.py#L4-L11)

## Quality Assurance and Contribution

Contributions are managed through a two-pass review process:
1.  **Rules Pass**: The code is judged against house rules (guidelines for Python, Web, and Security).
2.  **Merits Pass**: The change is evaluated for technical logic, edge cases, and performance costs.

```mermaid
sequenceDiagram
    participant Dev as Contributor
    participant Bot as Merge/FW Bot
    participant Repo as Odoo Repository
    Dev->>Repo: Push Branch (target-topic)
    Dev->>Repo: Open Pull Request
    Note over Repo: Review Pass 1: Guidelines
    Note over Repo: Review Pass 2: Merits
    Repo-->>Dev: Feedback/Approval
    Bot->>Repo: Merge to Target
    Bot->>Repo: Forward-port to newer versions
```

The sequence diagram illustrates the lifecycle of a contribution from branch push to forward-porting.

Sources: [skills/odoo-review/SKILL.md:15-46](skills/odoo-review/SKILL.md#L15-L46), [skills/odoo-git/SKILL.md:105-136](skills/odoo-git/SKILL.md#L105-L136), [CONTRIBUTING.md:1-12](CONTRIBUTING.md#L1-L12)

## Summary

Odoo operates as a highly integrated, modular ERP platform. Its development is governed by strict coding standards to ensure that diverse modules from various authors function cohesively. By utilizing a unified ORM, standardized web components, and a structured contribution process, Odoo maintains a scalable environment for business application development.
