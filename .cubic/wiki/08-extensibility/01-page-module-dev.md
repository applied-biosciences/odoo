---
title: "Developing Odoo Modules"
wiki_page_id: "page-module-dev"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [odoo/addons/base/models/ir_module.py](odoo/addons/base/models/ir_module.py)
- [odoo/cli/scaffold.py](odoo/cli/scaffold.py)
- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
</details>

# Developing Odoo Modules

Odoo modules, or addons, are the fundamental building blocks of the Odoo ecosystem. They extend the core functionality of the platform by adding new business logic, data models, web interfaces, and security rules. Developing a module involves structuring Python code for the backend, XML for views and data, and JavaScript for the web framework.

The framework manages module lifecycles through a central registry. This system handles installation, upgrades, and uninstallation while managing complex dependency graphs between different addons. Developers must follow specific architectural guidelines to ensure performance, security, and compatibility across different Odoo versions.

## Module Structure and Manifest

Every Odoo module resides in a directory containing a manifest file named `__manifest__.py`. This file serves as the entry point and provides essential metadata to the Odoo server.

### The Manifest File
The manifest is a Python dictionary that defines the module's identity, its dependencies, and the files it loads. Key fields include:
*  **name**: The public name of the module.
*  **version**: The version of the module.
*  **depends**: A list of other modules that must be installed first.
*  **data**: A list of XML or CSV files to load into the database.
*  **assets**: Defines JavaScript, CSS, and SCSS bundles.

Sources: [addons/api_doc/\_\_manifest\_\_.py:1-48](addons/api_doc/\_\_manifest\_\_.py#L1-L48), [skills/odoo-guidelines/SKILL.md:27](skills/odoo-guidelines/SKILL.md#L27)

### Scaffolding
The Odoo CLI provides a `scaffold` command to generate a standard module skeleton. This tool uses Jinja2 templates to create the necessary directory structure and files, such as `models/`, `views/`, and `security/`.

```python
def snake(s):
    """ snake cases a string for technical module naming """
    s = re.sub(r'(?<=[^A-Z])\B([A-Z])', r' \1', s)
    return '_'.join(s.lower().split())
```

Sources: [odoo/cli/scaffold.py:1-40](odoo/cli/scaffold.py#L1-L40), [odoo/cli/scaffold.py:53-61](odoo/cli/scaffold.py#L53-L61)

## The Module Lifecycle

Odoo tracks module states in the `ir.module.module` model. The system manages transitions between states like `uninstalled`, `to install`, `installed`, and `to upgrade`.

### Installation Logic
When you trigger an installation, Odoo calculates the transitive dependencies. It ensures all required modules are marked for installation. The system also checks for category exclusions to prevent incompatible modules from co-existing.

The following diagram illustrates the state transition flow during module operations:

```mermaid
graph TD
    uninstalled[Not Installed] -->|button_install| to_install[To be Installed]
    to_install -->|Registry Load| installed[Installed]
    installed -->|button_upgrade| to_upgrade[To be Upgraded]
    to_upgrade -->|Registry Load| installed
    installed -->|button_uninstall| to_remove[To be Removed]
    to_remove -->|module_uninstall| uninstalled
    uninstallable[Uninstallable] -->|Fix Dependencies| uninstalled
```

Sources: [odoo/addons/base/models/ir_module.py:171-178](odoo/addons/base/models/ir_module.py#L171-L178), [odoo/addons/base/models/ir_module.py:348-375](odoo/addons/base/models/ir_module.py#L348-L375)

### Dependency Management
Odoo uses a topological sort to load modules in the correct order based on their dependencies. It handles two types of dependencies:
1.  **Module Dependencies**: Other Odoo addons required for functionality.
2.  **External Dependencies**: Python libraries (pip) or system packages (apt) required by the module.

Sources: [odoo/addons/base/models/ir_module.py:313-335](odoo/addons/base/models/ir_module.py#L313-L335), [odoo/addons/base/models/ir_module.py:756-780](odoo/addons/base/models/ir_module.py#L756-L780)

## Data Models and ORM

Modules define business logic by extending or creating models using Odoo's Object-Relational Mapping (ORM).

### Model Layout
Developers should organize model classes with a consistent layout:
1.  Private attributes (`_name`, `_description`, `_inherit`).
2.  Field declarations (Standard fields followed by compute fields).
3.  Compute and constraint methods.
4.  Override methods (e.g., `create`, `write`).
5.  Public business methods.

Sources: [skills/odoo-guidelines/SKILL.md:31-33](skills/odoo-guidelines/SKILL.md#L31-L33)

### Module Metadata Fields
The `ir.module.module` model stores technical and descriptive data about each addon.

| Field | Type | Description |
| --- | --- | --- |
| `name` | Char | Technical name of the directory. |
| `state` | Selection | Current lifecycle state (e.g., installed, uninstalled). |
| `dependencies_id` | One2many | Link to required modules. |
| `auto_install` | Boolean | If true, installs automatically when dependencies are met. |
| `application` | Boolean | Marks the module as a top-level application in the UI. |

Sources: [odoo/addons/base/models/ir_module.py:255-300](odoo/addons/base/models/ir_module.py#L255-L300)

## Web Framework and Assets

Addons deliver frontend functionality through the `static/` directory. This includes JavaScript (Owl components), SCSS, and XML templates.

### Asset Bundles
Module assets are grouped into bundles defined in the manifest. Common bundles include:
*  `web.assets_backend`: For the main Odoo interface.
*  `web.assets_frontend`: For public websites and eCommerce.
*  `web.assets_unit_tests`: For frontend testing.

Sources: [addons/api_doc/\_\_manifest\_\_.py:20-40](addons/api_doc/\_\_manifest\_\_.py#L20-L40)

### Web Guidelines
To maintain consistency, web code must follow specific "house rules":
*  Organize files by feature rather than by type (e.g., put a component's JS, XML, and SCSS in the same folder).
*  Avoid using getters for simple reactive properties in Owl components.
*  Minimize patching existing JavaScript code; prefer inheritance or extension points.

Sources: [skills/odoo-web-guidelines/SKILL.md:14-30](skills/odoo-web-guidelines/SKILL.md#L14-L30)

## Security and Access Rights

Security is enforced through Access Control Lists (ACLs) and Record Rules. These are typically defined in the `security/` directory.

### Access Control
*  **Groups**: Defined in XML to categorize users (e.g., "Manager", "User").
*  **ACLs (`ir.access.csv`)**: Grant CRUD permissions for specific models to specific groups.
*  **Record Rules**: Python domains that restrict which records a user can see within a model based on their group.

Sources: [skills/odoo-guidelines/SKILL.md:43](skills/odoo-guidelines/SKILL.md#L43), [odoo/addons/base/models/ir_module.py:133-149](odoo/addons/base/models/ir_module.py#L133-L149)

### Admin Access Decoration
Critical module operations are protected by the `assert_log_admin_access` decorator, which verifies the user has administrator privileges before allowing access to methods like `button_install` or `button_uninstall`.

Sources: [odoo/addons/base/models/ir_module.py:100-117](odoo/addons/base/models/ir_module.py#L100-L117)

## Development Workflow and Review

Developing Odoo modules requires a disciplined approach to version control and code quality.

### Commit Conventions
Commit messages must follow a specific tag-based format: `[TAG] scope: summary`. Common tags include:
*  `[FIX]`: Bug fixes.
*  `[IMP]`: Incremental improvements (default for master branch).
*  `[ADD]`: Adding a new module.
*  `[REF]`: Refactoring existing code.

Sources: [skills/odoo-git/SKILL.md:32-68](skills/odoo-git/SKILL.md#L32-L68)

### Code Review Process
Reviews are performed in two passes:
1.  **Rules Pass**: Checking the diff against the official house guidelines (Odoo Guidelines and Web Guidelines).
2.  **Merits Pass**: Evaluating the logic for edge cases, performance at scale, and concurrency issues.

Sources: [skills/odoo-review/SKILL.md:27-52](skills/odoo-review/SKILL.md#L27-L52)
