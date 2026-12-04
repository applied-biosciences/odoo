---
title: "Developing Odoo Modules"
wiki_page_id: "pg-module-development"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [odoo/cli/scaffold.py](odoo/cli/scaffold.py)
- [odoo/addons/base/models/ir_module.py](odoo/addons/base/models/ir_module.py)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
- [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
</details>

# Developing Odoo Modules

Developing Odoo modules involves creating structured addons that extend the base functionality of the Odoo ERP framework. Modules consist of Python models for business logic, XML files for data and views, and static assets for web interface enhancements. 

The framework manages module lifecycles through the `ir.module.module` model, which tracks installation states, dependencies, and metadata defined in a manifest file. Developers use scaffolding tools to generate standard directory structures and follow specific house rules for coding, naming, and version control to ensure compatibility across the Odoo ecosystem.

## Module Structure and Scaffolding

Odoo provides a command-line interface to generate a module skeleton. The `scaffold` command creates a directory structure using predefined templates.

### Scaffolding Process
The `Scaffold` class in `odoo/cli/scaffold.py` handles the creation of new modules. It takes a module name and a destination directory as arguments. It converts the module name to snake_case for the directory name and PascalCase for class names within templates.

```mermaid
flowchart TD
    Start[User runs scaffold cmd] --> Input[Parse name and dest]
    Input --> Case[Convert to snake_case]
    Case --> Render[Jinja2 renders templates]
    Render --> Write[Write files to disk]
    Write --> End[Module skeleton ready]
```

The scaffolding tool renders files like `.py`, `.xml`, `.csv`, `.js`, `.rst`, and `.html` using Jinja2 templates to inject the module name and other parameters.
Sources: [odoo/cli/scaffold.py:12-20](odoo/cli/scaffold.py#L12-L20), [odoo/cli/scaffold.py:73-100](odoo/cli/scaffold.py#L73-L100)

### Standard Components
Every Odoo module must include a manifest file (`__manifest__.py`). This file contains metadata that the Odoo server uses to identify the module and its requirements.

| Component | Purpose |
| :--- | :--- |
| `__manifest__.py` | Declares module name, version, dependencies, and data files. |
| `models/` | Contains Python classes defining database schemas and business logic. |
| `views/` | Contains XML files defining the user interface (forms, lists, etc.). |
| `security/` | Defines access rights (`ir.model.access.csv`) and record rules. |
| `static/` | Holds web assets like JavaScript, SCSS, and Owl templates. |
| `data/` | Contains XML or CSV files for initial database records. |
Sources: [skills/odoo-guidelines/SKILL.md:20-40](skills/odoo-guidelines/SKILL.md#L20-L40), [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)

## The Module Manifest

The `__manifest__.py` file is a Python dictionary that configures the module's behavior and lifecycle. 

### Key Manifest Fields
- **name**: The human-readable title of the module.
- **depends**: A list of technical names of other modules that must be installed first.
- **data**: A list of XML/CSV files to load during installation or upgrade.
- **assets**: Defines bundles for JavaScript and CSS/SCSS files.
- **auto_install**: If True, the module installs automatically when its dependencies are met.

Sources: [addons/api_doc/__manifest__.py:1-45](addons/api_doc/__manifest__.py#L1-L45), [odoo/addons/base/models/ir_module.py:350-370](odoo/addons/base/models/ir_module.py#L350-L370)

## Module Lifecycle and State Management

The `ir.module.module` model manages the state of all addons in the system. The server tracks whether a module is `uninstalled`, `installed`, `to install`, `to upgrade`, or `to remove`.

### State Transition Logic
When a user requests an installation, Odoo calculates the dependency graph. It ensures all required modules are also marked for installation.

```mermaid
sequenceDiagram
    participant User
    participant Model as ir.module.module
    participant Deps as Dependencies
    User->>Model: button_install()
    Model->>Deps: check_external_dependencies()
    Model->>Model: _state_update('to install')
    Note over Model: Verify exclusions & categories
    Model-->>User: Return action to apply
```

Sources: [odoo/addons/base/models/ir_module.py:423-450](odoo/addons/base/models/ir_module.py#L423-L450), [odoo/addons/base/models/ir_module.py:530-550](odoo/addons/base/models/ir_module.py#L530-L550)

### Dependency and Exclusion Checks
Odoo validates that:
1. **External Dependencies**: Python libraries or binary tools required by the module are present on the system.
2. **Exclusions**: Incompatible modules are not installed simultaneously.
3. **Categories**: Exclusive categories (like localizations) only permit one module to be active at a time.

Sources: [odoo/addons/base/models/ir_module.py:423-440](odoo/addons/base/models/ir_module.py#L423-L440), [odoo/addons/base/models/ir_module.py:555-580](odoo/addons/base/models/ir_module.py#L555-L580)

## Development Guidelines

The Odoo project enforces "house rules" to maintain code quality and prevent runtime failures across thousands of community and enterprise modules.

### Python and ORM Rules
- **Naming**: Use snake_case for fields and methods. Use PascalCase for model classes.
- **Imports**: Follow specific ordering and avoid circular dependencies.
- **Batch Processing**: Perform ORM calls like `create` or `search` outside of loops to ensure performance.
- **Translations**: Only translate static literals in Python; do not use dynamic strings in `_()`.

Sources: [skills/odoo-guidelines/SKILL.md:20-40](skills/odoo-guidelines/SKILL.md#L20-L40)

### XML and View Inheritance
Inheritance must target specific elements by name or attributes, never by their position in the XML tree. This ensures that changes in parent modules do not break child module XPaths.
Sources: [skills/odoo-guidelines/SKILL.md:32](skills/odoo-guidelines/SKILL.md#L32)

### Git and Commit Conventions
Commits must follow the `[TAG] scope: summary` format. 
- **[FIX]**: Bug fixes in stable or master.
- **[IMP]**: Incremental improvements in master.
- **[ADD]**: New modules.

The commit body must explain **why** a change is made, not just what was changed. For bug fixes, it must include "Steps to reproduce".
Sources: [skills/odoo-git/SKILL.md:15-60](skills/odoo-git/SKILL.md#L15-L60)

## Technical Accuracy and Review

The `odoo-review` skill outlines the process for auditing module code. A review requires two passes:
1. **Rules Pass**: Checking the diff against the house rules (imports, naming, manifest structure).
2. **Merits Pass**: Hunting for logic errors, such as timezone issues, rounding, concurrency, or performance costs at scale.

Reviewers must also check for "code the diff never shows," such as potential breaks in modules that inherit from the modified module.
Sources: [skills/odoo-review/SKILL.md:20-50](skills/odoo-review/SKILL.md#L20-L50), [skills/odoo-review/SKILL.md:100-115](skills/odoo-review/SKILL.md#L100-L115)

## Conclusion

Developing Odoo modules requires adhering to a strict architecture where metadata in the manifest drives the lifecycle managed by the `ir.module.module` model. By using the `scaffold` CLI tool and following the project's specific coding guidelines for Python, XML, and Git, developers can build scalable and maintainable business applications. Accurate dependency management and rigorous code review are essential to ensure that individual modules integrate seamlessly into the larger ERP ecosystem.
