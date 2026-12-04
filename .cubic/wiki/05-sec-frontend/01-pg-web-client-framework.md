---
title: "Web Client Framework"
wiki_page_id: "pg-web-client-framework"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [odoo/addons/base/models/ir_qweb.py](odoo/addons/base/models/ir_qweb.py)
- [addons/web/__manifest__.py](addons/web/__manifest__.py)
- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
- [addons/project/__manifest__.py](addons/project/__manifest__.py)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
</details>

# Web Client Framework

The Web Client Framework provides the core infrastructure for building and managing the user interface. It handles asset delivery, component-based rendering, and client-server communication. The framework relies on the QWeb templating engine for generating XML and HTML fragments and uses asset bundles to manage JavaScript, SCSS, and Owl templates.

Sources: [addons/web/__manifest__.py](addons/web/__manifest__.py), [odoo/addons/base/models/ir_qweb.py:12-25](odoo/addons/base/models/ir_qweb.py#L12-L25)

## QWeb Templating Engine

QWeb is the primary templating engine used by the framework. It operates as an XML templating engine to generate HTML pages and fragments.

### Rendering Process
The QWeb engine transforms an XML template into a Python function during the compilation phase. This function acts as a generator that yields `MarkupSafe` output, which prevents injection attacks by escaping special characters.

1.  **Input**: An XML template or an `etree` object.
2.  **Compilation**: The `_compile` method generates a Python function from the template.
3.  **ORM Cache**: The system caches the compiled function to improve performance, as rendering time is more critical than compilation time.
4.  **Output**: The `_render` method consumes the generator to produce the final markup.

Sources: [odoo/addons/base/models/ir_qweb.py:27-46](odoo/addons/base/models/ir_qweb.py#L27-L46)

### Core Directives
Directives are specified as XML attributes prefixed with `t-`. The engine evaluates them in a specific order defined by `_directives_eval_order`.

| Directive | Purpose |
| :--- | :--- |
| `t-if` | Evaluates a Python expression for conditional rendering. |
| `t-foreach` | Iterates over a collection (list, dict, or range). |
| `t-call` | Calls another template and inserts its content. |
| `t-out` | Outputs a value with optional widget-based formatting. |
| `t-field` | Outputs a value specifically from a record field. |
| `t-set` | Assigns a value to a variable within the template scope. |

Sources: [odoo/addons/base/models/ir_qweb.py:118-208](odoo/addons/base/models/ir_qweb.py#L118-L208)

```mermaid
flowchart TD
    XML[XML Template Input] --> Compile[_compile Node Processing]
    Compile --> Directives{Evaluate t- Directives}
    Directives --> PythonFunc[Python Generator Function]
    PythonFunc --> Cache[(ORM Cache)]
    Cache --> Render[_render Method]
    Render --> Markup[MarkupSafe HTML Output]
```

The diagram shows the transformation of XML templates into safe HTML output through the QWeb compilation and rendering pipeline.
Sources: [odoo/addons/base/models/ir_qweb.py:53-75](odoo/addons/base/models/ir_qweb.py#L53-L75)

## Asset Management

The framework organizes frontend and backend resources into named bundles. These bundles aggregate JavaScript, SCSS, and XML templates to minimize HTTP requests and optimize loading.

### Bundle Structure
Bundles are defined in the `__manifest__.py` file of a module under the `assets` key. 

*  **web.assets_backend**: Resources for the main administrative interface.
*  **web.assets_frontend**: Resources for public-facing components like the website or portal.
*  **web._assets_core**: Essential utilities including the module loader, session management, and the environment (`env.js`).

Sources: [addons/web/__manifest__.py:22-150](addons/web/__manifest__.py#L22-L150), [addons/web/__manifest__.py:470-488](addons/web/__manifest__.py#L470-L488)

### Asset Processing
The framework minifies and aggregates files within these bundles. When a template uses the `t-call-assets` directive, the `ir.qweb` model generates the corresponding `<script>` and `<link>` tags.

```mermaid
sequenceDiagram
    participant Template as QWeb Template
    participant QWeb as ir.qweb
    participant Bundle as AssetsBundle
    participant Registry as Asset Registry
    
    Template->>QWeb: t-call-assets="bundle_name"
    QWeb->>Registry: _get_asset_paths(bundle_name)
    Registry-->>QWeb: List of file paths
    QWeb->>Bundle: Initialize AssetsBundle
    Bundle->>Bundle: Minify & Aggregate Files
    Bundle-->>QWeb: Generated URL (e.g. /web/assets/...)
    QWeb-->>Template: Output <script> or <link> tags
```

The sequence diagram illustrates how asset bundles are processed and rendered into the final HTML document.
Sources: [odoo/addons/base/models/ir_qweb.py:1022-1045](odoo/addons/base/models/ir_qweb.py#L1022-L1045), [odoo/addons/base/models/ir_qweb.py:1085-1100](odoo/addons/base/models/ir_qweb.py#L1085-L1100)

## Development Guidelines

The framework enforces specific house rules for code residing in `static/src/` and `static/tests/` to maintain consistency and performance.

### JavaScript and Owl
*  **Feature Organization**: Developers must organize files by feature rather than by technical type (e.g., keeping a component's JS and XML together).
*  **Patching**: Avoid patching existing JavaScript code. Instead, use the extension points provided by the framework.
*  **Getters**: Avoid using getters for computed values within classes or components.

Sources: [skills/odoo-web-guidelines/SKILL.md:21-35](skills/odoo-web-guidelines/SKILL.md#L21-L35)

### Static Resource Conventions
All addon resources under `static/` must follow the `odoo-web-guidelines`. This includes:
1.  **JavaScript**: Modern ES6+ modules using the standard module loader (`module_loader.js`).
2.  **Owl Templates**: XML files located in `static/src/**/*.xml` that define the UI components.
3.  **SCSS/CSS**: Style sheets that utilize framework variables like `_variables.scss` and `_maps.scss`.

Sources: [skills/odoo-web-guidelines/SKILL.md:12-19](skills/odoo-web-guidelines/SKILL.md#L12-L19), [addons/api_doc/__manifest__.py:21-30](addons/api_doc/__manifest__.py#L21-L30)

## Asset Bundle Configuration Table

| Bundle Name | Scope | Key Contents |
| :--- | :--- | :--- |
| `web.assets_backend` | Backend | Views, Field widgets, Kanban/List controllers, Search engine. |
| `web.assets_frontend` | Public | Website snippets, Portal styles, Minimal polyfills. |
| `web.assets_web` | Core | `main.js`, `start.js`, Backend assets. |
| `web.assets_unit_tests` | Testing | Test helpers, Mock servers, `.test.js` files. |

Sources: [addons/web/__manifest__.py:31-250](addons/web/__manifest__.py#L31-L250), [addons/project/__manifest__.py:60-150](addons/project/__manifest__.py#L60-L150)

## Summary
The Web Client Framework provides a structured environment for UI development by combining the QWeb engine's server-side capabilities with an optimized asset management system. By enforcing feature-based organization and strict coding guidelines, it ensures that addon modules remain maintainable and performant across the entire application ecosystem.

Sources: [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md), [odoo/addons/base/models/ir_qweb.py:9-15](odoo/addons/base/models/ir_qweb.py#L9-L15)
