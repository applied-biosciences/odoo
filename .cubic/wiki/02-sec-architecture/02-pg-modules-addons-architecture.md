---
title: "Modules & Addons Architecture"
wiki_page_id: "pg-modules-addons-architecture"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [odoo/addons/base/models/ir_module.py](odoo/addons/base/models/ir_module.py)
- [skills/odoo-guidelines/guidelines/module_structure.md](skills/odoo-guidelines/guidelines/module_structure.md)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [odoo/cli/scaffold.py](odoo/cli/scaffold.py)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
- [addons/sale/__manifest__.py](addons/sale/__manifest__.py)
- [odoo/addons/base/data/ir_module_module.xml](odoo/addons/base/data/ir_module_module.xml)
</details>

# Modules & Addons Architecture

The Odoo Modules & Addons Architecture defines a modular system where discrete units of software, called addons, extend the core framework or other addons. Each module encapsulates its own data models, logic, views, and web assets. The system uses a manifest-driven approach to manage dependencies, installation states, and resource loading.

## Module Structure and Organization

Odoo modules follow a standardized directory structure to ensure consistency and facilitate automatic discovery by the framework. Files and directories must use Python identifiers (lowercase, alphanumeric, and underscores).

### Standard Directory Mapping
| Directory | Purpose |
| :--- | :--- |
| `models/` | Contains Python files defining data models and business logic. |
| `views/` | Contains XML files for backend UI definitions (form, tree, search). |
| `data/` | Contains XML or CSV files for non-relational initial data and configurations. |
| `security/` | Contains `ir.access.csv` for permissions and XML for security groups/rules. |
| `static/` | Contains web assets including JS, CSS, SCSS, and images. |
| `controllers/` | Contains Python files for handling HTTP routes. |
| `wizard/` | Contains transient models and their respective views. |
| `report/` | Contains definitions for printable PDF reports and SQL-based statistics. |
| `tests/` | Contains Python and JavaScript test suites. |

Sources: [skills/odoo-guidelines/guidelines/module_structure.md:3-20](skills/odoo-guidelines/guidelines/module_structure.md#L3-L20), [skills/odoo-guidelines/SKILL.md:23-28](skills/odoo-guidelines/SKILL.md#L23-L28)

### Naming Conventions
*  **Models**: Use one class per file. Name the file after the model, replacing dots with underscores (e.g., `res_partner.py`).
*  **Views**: Backend views use the `*_views.xml` suffix. Portal or QWeb templates use `*_templates.xml`.
*  **Data**: Static data files use the `*_data.xml` suffix, while demo data uses `*_demo.xml`.

Sources: [skills/odoo-guidelines/guidelines/module_structure.md:6-12](skills/odoo-guidelines/guidelines/module_structure.md#L6-L12)

## The Module Manifest (`__manifest__.py`)

Every module must contain a `__manifest__.py` file. This file is a Python dictionary that declares module metadata, dependencies, and the loading order of data and assets.

### Manifest Components
*  **Metadata**: Includes `name`, `summary`, `description`, `author`, and `license`.
*  **Dependencies**: The `depends` list specifies other modules required for this module to function.
*  **Data Loading**: The `data` list defines the order in which XML and CSV files are loaded into the database.
*  **Assets**: The `assets` dictionary manages the inclusion of JavaScript and SCSS files in different bundles (e.g., `web.assets_backend`).

Sources: [addons/api_doc/__manifest__.py:1-44](addons/api_doc/__manifest__.py#L1-L44), [addons/sale/__manifest__.py:1-105](addons/sale/__manifest__.py#L1-L105)

## Module Lifecycle and State Management

The `ir.module.module` model tracks the lifecycle of all modules within the database. The system manages modules through specific states and handles complex dependency resolutions during installation or upgrades.

### Module States
Modules transition through the following states:
*  **uninstallable**: The module cannot be installed (e.g., missing physical files).
*  **uninstalled**: The module is available but not active.
*  **installed**: The module is fully loaded and active.
*  **to install / to upgrade / to remove**: Transient states used during batch operations.

Sources: [odoo/addons/base/models/ir_module.py:129-136](odoo/addons/base/models/ir_module.py#L129-L136)

### Installation Flow
The framework ensures that all dependencies are satisfied before installing a module. If a module is marked for installation, the system recursively identifies and marks its dependencies.

```mermaid
flowchart TD
    Start[User Clicks Install] --> CheckDeps[Check Dependencies]
    CheckDeps --> Exist{All Exist?}
    Exist -- No --> Error[UserError: Missing Dependency]
    Exist -- Yes --> ExtDeps[Check External/System Deps]
    ExtDeps -- Fail --> SysError[UserError: System Pkg Missing]
    ExtDeps -- Pass --> StateUpdate[Set State to 'to install']
    StateUpdate --> Recursive[Apply to Dependencies Recursive]
    Recursive --> Registry[Reload Registry & Load Data]
```

Sources: [odoo/addons/base/models/ir_module.py:469-520](odoo/addons/base/models/ir_module.py#L469-L520), [odoo/addons/base/models/ir_module.py:532-550](odoo/addons/base/models/ir_module.py#L532-L550)

### Dependency Management
The system supports two primary dependency types:
1.  **Hard Dependencies**: Defined in the manifest `depends` list. Installation fails if these are missing.
2.  **Auto-Installation**: If `auto_install` is true, the module installs automatically once all its dependencies are present.

Sources: [odoo/addons/base/models/ir_module.py:339-342](odoo/addons/base/models/ir_module.py#L339-L342), [odoo/addons/base/models/ir_module.py:536-545](odoo/addons/base/models/ir_module.py#L536-L545)

## Database Representation

Module metadata is stored in the `ir.module.module` table. This model also computes views, reports, and menus associated with each module for administrative oversight.

### Key Model Fields
| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | Char | The technical directory name of the module. |
| `state` | Selection | Current status (installed, uninstalled, etc.). |
| `latest_version` | Char | The version currently installed in the database. |
| `installed_version`| Char | The version found on the disk manifest. |
| `dependencies_id` | One2many | List of required modules. |
| `exclusion_ids` | One2many | Modules that cannot be installed alongside this one. |

Sources: [odoo/addons/base/models/ir_module.py:276-324](odoo/addons/base/models/ir_module.py#L276-L324)

## Scaffolding and Module Generation

The Odoo CLI provides a `scaffold` command to generate the standard directory structure and boilerplate code for new modules. This ensures developers start with a compliant architecture.

The `Scaffold.render_to` method uses Jinja2 templates to create:
*  Python files (`__init__.py`, `models/models.py`).
*  Manifest file (`__manifest__.py`).
*  Views and security directories.
*  Properly snake_cased technical names based on the provided module name.

Sources: [odoo/cli/scaffold.py:13-72](odoo/cli/scaffold.py#L13-L72)

## Architecture Summary

The Modules & Addons Architecture provides a robust framework for extensibility. By enforcing a strict directory structure and manifest-based dependency management, Odoo ensures that modules can be developed, tested, and deployed independently while maintaining system integrity. The `ir.module.module` model acts as the central orchestrator, managing module transitions and ensuring that the database registry stays synchronized with the physical code on disk.
