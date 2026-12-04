---
title: "OWL UI Framework"
wiki_page_id: "pg-owl-ui-framework"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/web/static/lib/owl/owl.js](addons/web/static/lib/owl/owl.js)
- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
- [skills/odoo-web-guidelines/guidelines/javascript.md](skills/odoo-web-guidelines/guidelines/javascript.md)
- [addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js](addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js)
- [addons/project/__manifest__.py](addons/project/__manifest__.py)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
</details>

# OWL UI Framework

The OWL (Odoo Web Library) UI framework provides a component-based system for building modern web interfaces within Odoo. It manages reactivity, component lifecycles, and template rendering using an efficient virtual DOM-like approach.

Sources: [addons/web/static/lib/owl/owl.js](addons/web/static/lib/owl/owl.js), [skills/odoo-web-guidelines/SKILL.md:11-15](skills/odoo-web-guidelines/SKILL.md#L11-L15)

## Core Architecture

OWL operates on a declarative programming model where the UI is a function of the state. It uses a virtual DOM to compute differences and update only the necessary parts of the actual browser DOM.

### Component System
Components represent the fundamental building blocks. Each component encapsulates its own logic, state, and template.

- **Templates**: Components use XML-based templates to define their structure.
- **Markup**: The framework provides a `markup` function to handle safe HTML strings within JavaScript logic.
- **Registry**: Features and views are registered in a central `registry` to allow dynamic loading and extensions.

Sources: [addons/web/static/lib/owl/owl.js](addons/web/static/lib/owl/owl.js), [addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js:5-10](addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js#L5-L10)

### Logic and State Management
The framework emphasizes clear state management and avoids hidden logic.

- **Avoid Getters**: Guidelines prohibit using getters for computations. You must use plain functions or Owl `computed` values for derived state to ensure reactivity and clarity.
- **Reactivity**: Owl re-renders components only when the reactive state they depend on changes.

Sources: [skills/odoo-web-guidelines/guidelines/javascript.md:7-14](skills/odoo-web-guidelines/guidelines/javascript.md#L7-L14)

## Organizational Patterns

The project enforces strict organizational rules to maintain a maintainable codebase.

### Feature-Based Organization
Code is organized by feature rather than technical type. A single folder contains all related files for a specific feature, including components, plugins, services, hooks, templates, and styles.

Sources: [skills/odoo-web-guidelines/guidelines/javascript.md:1-5](skills/odoo-web-guidelines/guidelines/javascript.md#L1-L5)

### Extension Mechanisms
The framework discourages direct monkey-patching of JavaScript code.

- **Extension Points**: Developers should design proper extension points instead of using the `patch` function.
- **Patching Policy**: While `patch` is discouraged inside Odoo's core, it is permitted in external modules when no other extension point exists.

Sources: [skills/odoo-web-guidelines/guidelines/javascript.md:16-21](skills/odoo-web-guidelines/guidelines/javascript.md#L16-L21)

## Framework Lifecycle

The following diagram illustrates the component rendering process within OWL.

```mermaid
flowchart TD
    StateChange[State Changes] --> TriggerRender[Trigger Re-render]
    TriggerRender --> VirtualDOM[Generate Virtual DOM]
    VirtualDOM --> Patch[Diff and Patch]
    Patch --> BrowserDOM[Update Browser DOM]
    BrowserDOM --> LifecycleHook[onRendered Hook]
```

This flow ensures that DOM manipulations are batched and efficient.

Sources: [addons/web/static/lib/owl/owl.js](addons/web/static/lib/owl/owl.js)

## Integration in Odoo Addons

Odoo modules integrate OWL components via manifest files and the web client registry.

### Asset Bundles
Addons specify their JavaScript and OWL assets in the `__manifest__.py` file under the `assets` key. Common bundles include:
- `web.assets_backend`: For core ERP interface components.
- `web.assets_frontend`: For website and portal components.

Sources: [addons/project/__manifest__.py:47-65](addons/project/__manifest__.py#L47-L65)

### Registry and Markup Usage
Addons use the `registry` to add new view types or example data, and `markup` to safely inject HTML snippets into component descriptions.

```javascript
import { markup } from "@odoo/owl";
import { registry } from "@web/core/registry";

const bullet = markup`<span class="o_status"></span>`;
registry.category("kanban_examples").add('feature_name', { bullets: [bullet] });
```

Sources: [addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js:7-12, 110](addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js#L7-L12)

## Guidelines for Reviewers

When reviewing OWL code, specific checks must be performed to ensure compliance with the architectural standards.

| Check Category | Rule | Description |
| --- | --- | --- |
| **Logic** | No Getters | Use `computed` or functions for derived state. |
| **Structure** | Feature Folders | Ensure templates and JS live in the same feature directory. |
| **Extensions** | Minimize Patches | Verify if a native extension point exists before using `patch()`. |
| **Templates** | XML Syntax | Confirm Owl template syntax is valid for the target Odoo version. |

Sources: [skills/odoo-review/SKILL.md:1-15](skills/odoo-review/SKILL.md#L1-L15), [skills/odoo-web-guidelines/guidelines/javascript.md:7-14](skills/odoo-web-guidelines/guidelines/javascript.md#L7-L14)

## Summary

The OWL UI Framework provides Odoo with a high-performance, reactive component system. By strictly organizing code by feature and enforcing explicit state management via computed properties instead of getters, the framework ensures a scalable and maintainable web architecture. Integration is handled through asset bundles and centralized registries, allowing for a modular and extensible UI environment.
