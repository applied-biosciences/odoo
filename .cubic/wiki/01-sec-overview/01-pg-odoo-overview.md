---
title: "Odoo Overview"
wiki_page_id: "pg-odoo-overview"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
- [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
- [odoo/addons/base/data/ir_module_module.xml](odoo/addons/base/data/ir_module_module.xml)
</details>

# Odoo Overview

Odoo is a suite of web-based open-source business applications that integrate to form a full-featured Enterprise Resource Planning (ERP) system. The project provides various modular applications such as CRM, Website Builder, eCommerce, and Project Management, allowing users to employ them as standalone tools or as an integrated suite. 

The framework facilitates business operations by providing a unified database where different modules share data and logic. Developers interact with the system through a modular architecture where addons extend core functionality using Python for logic and XML for views and data.

Sources: [README.md:1-20](README.md#L1-L20), [addons/api_doc/__manifest__.py:5-12](addons/api_doc/__manifest__.py#L5-L12)

## Core Application Suite

Odoo categorizes its functionality into distinct applications. Each application targets a specific business domain while maintaining seamless integration with other installed apps.

### Key Business Applications

| Application | Primary Purpose | Source |
| :--- | :--- | :--- |
| **CRM** | Manages customer relationships and sales pipelines. | [README.md:12](README.md#L12) |
| **Website Builder** | Provides an inline editor for creating web pages. | [README.md:13](README.md#L13) |
| **Project** | Tracks tasks, issues, and collaborative work. | [README.md:16](README.md#L16) |
| **Accounting** | Handles billing, taxes, budgets, and assets. | [odoo/addons/base/data/ir_module_module.xml:34-44](odoo/addons/base/data/ir_module_module.xml#L34-L44) |
| **Inventory** | Manages warehouse operations and barcode scanning. | [odoo/addons/base/data/ir_module_module.xml:186-196](odoo/addons/base/data/ir_module_module.xml#L186-L196) |
| **Human Resources** | Manages employees and appraisals. | [README.md:19](README.md#L19) |

## Development Architecture

Odoo utilizes a tiered architecture consisting of the Odoo ORM, the Web Framework, and a modular Addon system.

### Addon Structure and Guidelines
Developers follow strict house rules for addon code. Code is generally split between server-side logic (Python) and client-side presentation (JavaScript/Owl).

*  **Server-Side:** Rules cover module structure, manifest configuration, Python/ORM usage, and security (access rights and record rules).
*  **Web Framework:** Rules apply to JavaScript, Owl templates (XML), and SCSS located in the `static/` directory.

Sources: [skills/odoo-guidelines/SKILL.md:1-40](skills/odoo-guidelines/SKILL.md#L1-L40), [skills/odoo-web-guidelines/SKILL.md:1-25](skills/odoo-web-guidelines/SKILL.md#L1-L25)

### Module Extension Logic
The following diagram illustrates how modules interact and extend the base system.

```mermaid
flowchart TD
    Base[Base Module] -->|Extended by| AddonA[Addon A]
    Base -->|Extended by| AddonB[Addon B]
    AddonA -->|Depends on| Dep[Dependencies]
    AddonB -->|Inherits| Views[XML Views]
    AddonB -->|Overrides| Logic[Python Methods]
```

The diagram shows the hierarchical and interdependent nature of Odoo modules where addons inherit from the base system or other modules. 
Sources: [skills/odoo-review/SKILL.md:85-110](skills/odoo-review/SKILL.md#L85-L110)

## API and Documentation
The `api_doc` module provides dynamic documentation for developers. It generates a documentation page at the `/doc` URL by scanning the database to list available models, fields, and methods.

### Dynamic API Features
*  **Model Listing:** Lists all registered models in the current database.
*  **Field/Method Inspection:** Displays field types and method signatures.
*  **Playground:** Provides an interface to execute methods over HTTP with multi-language code examples.

Sources: [addons/api_doc/__manifest__.py:5-12](addons/api_doc/__manifest__.py#L5-L12)

## Contribution and Versioning

The project maintains separate policies for stable and master branches to ensure system reliability.

### Branch Management

| Branch Type | Usage Policy | Source |
| :--- | :--- | :--- |
| **Stable** | Only bug fixes are allowed. Existing style supersedes guidelines to keep diffs minimal. | [skills/odoo-review/SKILL.md:75-80](skills/odoo-review/SKILL.md#L75-L80) |
| **Master** | Used for incremental improvements (`[IMP]`) and new features. | [skills/odoo-git/SKILL.md:110-115](skills/odoo-git/SKILL.md#L110-L115) |

### Commit Standards
Commits must include a tag (e.g., `[FIX]`, `[IMP]`, `[REF]`), a scope, and a summary. The body must explain the "why" behind the change, followed by reference trailers like task IDs.

```mermaid
graph TD
    Commit[Commit Message] --> Header[Header: TAG scope: Summary]
    Commit --> Body[Body: Why the change was made]
    Commit --> Trailers[Trailers: task-123 / opw-456]
```

This diagram outlines the required structure for any code contribution to the Odoo repository.
Sources: [skills/odoo-git/SKILL.md:15-60](skills/odoo-git/SKILL.md#L15-L60)

## Technical Review Process

Code reviews are conducted in two passes: a **Rules pass** (verifying against house guidelines) and a **Merits pass** (judging technical logic, edge cases, and performance). Reviewers must confirm that changes to methods or fields do not break consumers in other modules, as Odoo modules frequently override and reference each other's components.

Sources: [skills/odoo-review/SKILL.md:25-70](skills/odoo-review/SKILL.md#L25-L70)
