---
title: "Web Client & OWL Framework"
wiki_page_id: "page-owl-webclient"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
- [addons/web/__manifest__.py](addons/web/__manifest__.py)
- [addons/project/__manifest__.py](addons/project/__manifest__.py)
- [addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js](addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js)
- [addons/website/static/tests/interactions/snippets/faq_horizontal.test.js](addons/website/static/tests/interactions/snippets/faq_horizontal.test.js)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
</details>

# Web Client & OWL Framework

The Web Client is the primary interface for Odoo users. It provides the infrastructure to run business applications in the browser. The system uses the Owl framework (Odoo Web Library) as its base for building UI components. Owl manages the lifecycle, rendering, and state management of every interface element. Sources: [addons/web/__manifest__.py:3-10](addons/web/__manifest__.py#L3-L10).

## Architecture and Core Framework

The framework initializes through a specific sequence of asset loads. The `module_loader.js` script manages the loading and resolution of JavaScript modules. Core framework logic resides in the `web._assets_core` bundle. This bundle contains the environment setup, user session management, and the Owl library itself. Sources: [addons/web/__manifest__.py:545-558](addons/web/__manifest__.py#L545-L558).

This flowchart illustrates the dependency hierarchy of the Web Client asset bundles:

```mermaid
flowchart TD
    ML[module_loader.js] --> Core[web._assets_core]
    Core --> OWL[owl.js]
    Core --> ENV[env.js]
    OWL --> Backend[web.assets_backend]
    ENV --> Backend
    Backend --> AppSpecific[Application Specific Assets]
    AppSpecific --> Project[project.webclient]
    AppSpecific --> Website[web.assets_frontend]
```

The asset management system allows modules to extend the Web Client by adding files to specific bundles. Sources: [addons/web/__manifest__.py:42-110](addons/web/__manifest__.py#L42-L110), [addons/project/__manifest__.py:118-205](addons/project/__manifest__.py#L118-L205).

## Component Management and Registry

Odoo uses a registry system to organize framework extensions. The `registry` service acts as a central store for different categories of UI logic. For example, the `kanban_examples` category stores templates for specific project workflows. Sources: [addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js:142](addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js#L142).

### OWL Integration
Components often use the `markup` function from the Owl library. This function identifies strings as safe for HTML rendering. Developers use the `_t` function for translation within JavaScript files. Sources: [addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js:1-10](addons/project/static/src/views/project_task_kanban/project_task_kanban_examples.js#L1-L10).

| Feature | Description | Source Identifier |
| :--- | :--- | :--- |
| Markup | Declares safe HTML content | `markup` |
| Registry | Stores shared UI configuration | `registry` |
| Translation | Handles UI string localization | `_t` |
| Core Registry | Main system registry category | `@web/core/registry` |

## Asset Bundle Categories

Odoo separates front-end resources into several primary bundles defined in module manifests.

*  **web.assets_backend**: Contains the logic for the internal ERP interface, including views, models, and the search system. Sources: [addons/web/__manifest__.py:42-110](addons/web/__manifest__.py#L42-L110).
*  **web.assets_frontend**: Contains resources for the public website, including Bootstrap integration and basic Owl support. Sources: [addons/web/__manifest__.py:180-250](addons/web/__manifest__.py#L180-L250).
*  **web._assets_core**: Defines the minimal set of tools required to start the framework. Sources: [addons/web/__manifest__.py:545-558](addons/web/__manifest__.py#L545-L558).

## Web Development Guidelines

Developers must follow strict house rules when writing Web Client code. These rules apply to JavaScript, Owl templates (XML), and SCSS files located in `static/src/`. Sources: [skills/odoo-web-guidelines/SKILL.md:1-10](skills/odoo-web-guidelines/SKILL.md#L1-L10).

1.  **Organization**: You must organize files by feature rather than by file type.
2.  **Getters**: You should avoid using getters for computed values in classes or components.
3.  **Patching**: You must avoid patching existing JavaScript code when extending behavior. Sources: [skills/odoo-web-guidelines/SKILL.md:20-25](skills/odoo-web-guidelines/SKILL.md#L20-L25).

## Interaction Testing

Odoo validates Web Client behavior using the Hoot test framework. These tests simulate user interactions within browser environments. The `startInteractions` function initializes the snippet logic being tested. Tests use `expect` and DOM query utilities like `queryOne` to verify state changes. Sources: [addons/website/static/tests/interactions/snippets/faq_horizontal.test.js:1-50](addons/website/static/tests/interactions/snippets/faq_horizontal.test.js#L1-L50).

The following sequence shows an interaction test flow:

```mermaid
sequenceDiagram
    participant Test as "Test Runner (Hoot)"
    participant Core as "Web Core Interaction"
    participant DOM as "Browser DOM"
    Test->>Core: startInteractions(Template)
    Core->>DOM: Render Component
    Test->>DOM: queryOne("#target")
    DOM-->>Test: Element Reference
    Test->>DOM: scroll(target)
    Test->>DOM: expect(position).toBe(expected)
```

Testing tools also include a whitelist system to identify which interactions are enabled during a specific test run. Sources: [addons/website/static/tests/interactions/snippets/faq_horizontal.test.js:8-14](addons/website/static/tests/interactions/snippets/faq_horizontal.test.js#L8-L14).

## Conclusion

The Web Client & OWL Framework provides a modular, bundle-based architecture. It relies on a central registry to manage UI extensibility and follows strict development guidelines to maintain code quality. Testing is integrated via the Hoot framework to ensure reliable browser interactions.
