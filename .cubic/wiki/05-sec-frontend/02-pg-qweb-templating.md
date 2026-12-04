---
title: "QWeb Templating Engine"
wiki_page_id: "pg-qweb-templating"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [odoo/addons/base/models/ir\_qweb.py](odoo/addons/base/models/ir_qweb.py)
- [odoo/addons/base/tests/test\_ir\_qweb.py](odoo/addons/base/tests/test_ir_qweb.py)
- [addons/html\_builder/models/ir\_qweb.py](addons/html_builder/models/ir_qweb.py)
- [addons/website/views/snippets/s\_table\_of\_content.xml](addons/website/views/snippets/s_table_of_content.xml)
- [addons/website\_blog/views/website_blog_templates.xml](addons/website_blog/views/website_blog_templates.xml)
- [addons/website\_hr\_recruitment/data/hr\_job\_demo.xml](addons/website_hr_recruitment/data/hr_job_demo.xml)
</details>

# QWeb Templating Engine

QWeb is the primary XML templating engine for the Odoo ecosystem. It generates XML or HTML fragments and pages by processing template directives defined as XML attributes.

Sources: [odoo/addons/base/models/ir\_qweb.py:11-20](odoo/addons/base/models/ir\_qweb.py#L11-L20)

## Architecture and Rendering Process

QWeb functions through a two-stage pipeline: compilation and rendering. The engine converts XML input into a Python generator function, which it then executes to produce the final output.

### The Two-Stage Pipeline

1.  **Compile Time:** The `_compile` method transforms an XML etree into a Python function. This function acts as a generator that yields output line by line. The engine caches these generated functions in the ORM to optimize performance.
2.  **Rendering Time:** The `_render` method consumes the Python generator. It passes dynamic values and context into the compiled function to create the final `MarkupSafe` output.

Sources: [odoo/addons/base/models/ir\_qweb.py:27-46](odoo/addons/base/models/ir\_qweb.py#L27-L46)

### Component Interaction

The following diagram illustrates the internal method flow when Odoo requests a template render:

```mermaid
flowchart TD
    Start[Odoo Request] --> Render[_render]
    Render --> Compile[_compile]
    Compile --> CompileNode[_compile_node]
    
    subgraph Compilation Logic
    CompileNode --> Static{Is Static?}
    Static -- Yes --> CompileStatic[_compile_static_node]
    Static -- No --> EvalOrder[_directives_eval_order]
    EvalOrder --> LoopDirectives[_compile_directives loop]
    LoopDirectives --> DirectiveHandler[_compile_directive_NAME]
    end
    
    CompileStatic --> ResultFunction[Python Generator Function]
    DirectiveHandler --> ResultFunction
    ResultFunction --> Render
    Render --> Markup[MarkupSafe Output]
```

This flow ensures that static nodes are handled efficiently while dynamic directives are processed in a specific, deterministic order.
Sources: [odoo/addons/base/models/ir\_qweb.py:53-75](odoo/addons/base/models/ir\_qweb.py#L53-L75)

## Core Directives

Directives are XML attributes prefixed with `t-`. They control logic, data injection, and template composition.

### Logic and Control Flow
*  **Conditionals:** `t-if`, `t-elif`, and `t-else` handle conditional rendering. The compiler checks the DOM structure to ensure `t-else` or `t-elif` immediately follow a `t-if`.
*  **Loops:** `t-foreach` iterates over collections. It requires `t-as` to define the variable name for the current item. QWeb automatically provides helper variables like `*_index`, `*_first`, and `*_last`.
*  **Security:** `t-groups` restricts element visibility to specific Odoo user groups using the `res.users.has_group` method.

Sources: [odoo/addons/base/models/ir\_qweb.py:84-138](odoo/addons/base/models/ir\_qweb.py#L84-L138)

### Data and Attributes
*  **Output:** `t-out` evaluates a Python expression and escapes the result for safety. `t-field` specifically renders Odoo record fields and supports specialized widgets.
*  **Variable Assignment:** `t-set` assigns values to variables within the template scope. Values can be set via `t-value` (Python expression) or `t-valuef` (format string).
*  **Dynamic Attributes:** `t-att` (dictionary), `t-att-NAME` (expression), and `t-attf-NAME` (format string) create dynamic HTML attributes.

Sources: [odoo/addons/base/models/ir\_qweb.py:145-200](odoo/addons/base/models/ir\_qweb.py#L145-L200)

### Directive Evaluation Order
QWeb processes directives in a strict sequence to ensure predictable behavior when multiple directives exist on a single element.

| Priority | Directive | Purpose |
| :--- | :--- | :--- |
| 1 | `elif` / `else` | Conditional branches |
| 2 | `groups` | Access control |
| 3 | `foreach` | Iteration |
| 4 | `if` | Primary condition |
| 5 | `call` | Sub-template invocation |
| 6 | `out` / `field` | Content injection |
| 7 | `set` | Variable definition |

Sources: [odoo/addons/base/models/ir\_qweb.py:657-684](odoo/addons/base/models/ir\_qweb.py#L657-L684)

## Template Composition

### Template Calling
The `t-call` directive invokes another template. It copies the current rendering values and allows the caller to pass content into the sub-template using a "magic" variable `0`.

```xml
<t t-call="website.layout">
    <div>My Content</div> <!-- This becomes '0' in the layout template -->
</t>
```

Sources: [odoo/addons/base/models/ir\_qweb.py:155-167](odoo/addons/base/models/ir\_qweb.py#L155-L167), [addons/website\_blog/views/website\_blog\_templates.xml:10-15](addons/website\_blog/views/website\_blog\_templates.xml#L10-L15)

### Asset Management
The `t-call-assets` directive aggregates and minifies JavaScript and CSS bundles. It generates the necessary `<script>` and `<link>` tags for a specified bundle.

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `t-css` | Boolean | True | Include CSS files |
| `t-js` | Boolean | True | Include JS files |
| `t-async` | Boolean | False | Load assets asynchronously |
| `defer_load` | Boolean | False | Add 'defer' attribute to scripts |

Sources: [odoo/addons/base/models/ir\_qweb.py:176-180](odoo/addons/base/models/ir\_qweb.py#L176-L180), [odoo/addons/base/models/ir\_qweb.py:1071-1085](odoo/addons/base/models/ir\_qweb.py#L1071-L1085)

## Advanced Technical Implementation

### MarkupSafe and Security
QWeb uses `MarkupSafe` to mitigate injection attacks. Untrusted user input is automatically escaped unless explicitly marked as safe. The engine also filters malicious URL schemes like `javascript:` in dynamic attributes.
Sources: [odoo/addons/base/models/ir\_qweb.py:38-42](odoo/addons/base/models/ir\_qweb.py#L38-L42), [odoo/addons/base/models/ir\_qweb.py:1145-1150](odoo/addons/base/models/ir\_qweb.py#L1145-L1150)

### Error Context and Pathing
When a rendering error occurs, QWeb uses the `_qweb_error_path_xml` context variable to trace the exact XML node responsible. The `QWebErrorInfo` class summarizes the template, path, and element that triggered the exception.
Sources: [odoo/addons/base/models/ir\_qweb.py:271-300](odoo/addons/base/models/ir\_qweb.py#L271-L300), [odoo/addons/base/models/ir\_qweb.py:380-400](odoo/addons/base/models/ir\_qweb.py#L380-L400)

### Snippet System (HTML Builder)
The `html_builder` module extends QWeb to support web editor snippets. It adds the `t-snippet` and `t-install` directives. These allow the frontend editor to recognize and manipulate template fragments as draggable building blocks.
Sources: [addons/html\_builder/models/ir\_qweb.py:13-30](addons/html\_builder/models/ir\_qweb.py#L13-L30)

## Conclusion
The QWeb engine provides a robust, cached, and secure method for generating dynamic web content in Odoo. By combining a strict compilation pipeline with a versatile directive system, it allows developers to build complex, high-performance user interfaces and reports while maintaining high security through automatic escaping and access control.
