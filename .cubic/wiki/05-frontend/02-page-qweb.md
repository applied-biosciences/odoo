---
title: "QWeb Templating Engine"
wiki_page_id: "page-qweb"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [odoo/addons/base/models/ir_qweb.py](odoo/addons/base/models/ir_qweb.py)
- [odoo/addons/base/tests/test_ir_qweb.py](odoo/addons/base/tests/test_ir_qweb.py)
- [addons/website/views/snippets/s_table_of_content.xml](addons/website/views/snippets/s_table_of_content.xml)
- [addons/website_blog/views/website_blog_templates.xml](addons/website_blog/views/website_blog_templates.xml)
- [addons/html_builder/models/ir_qweb.py](addons/html_builder/models/ir_qweb.py)
</details>

# QWeb Templating Engine

QWeb is the primary XML templating engine for the Odoo framework. It generates HTML pages, fragments, and XML documents by processing template directives defined as XML attributes. The engine uses a combination of static template structures and dynamic logic to produce secure, escaped output.

Sources: [odoo/addons/base/models/ir_qweb.py:15-20](odoo/addons/base/models/ir_qweb.py#L15-L20)

## Rendering Pipeline

The QWeb engine operates through a two-stage pipeline consisting of compilation and rendering. The engine accepts an XML element tree (etree) as input and produces a `MarkupSafe` string.

### Compilation Stage
The `_compile` method converts an input etree into a Python generator function. This function yields the output line by line. The engine caches these generated functions in the ORM to optimize performance. During compilation, the engine removes dynamic `t-` attributes and replaces them with corresponding Python code.

Sources: [odoo/addons/base/models/ir_qweb.py:34-45](odoo/addons/base/models/ir_qweb.py#L34-L45), [odoo/addons/base/models/ir_qweb.py:108-112](odoo/addons/base/models/ir_qweb.py#L108-L112)

### Execution Flow
The following diagram illustrates the call sequence during a rendering request:

```mermaid
flowchart TD
    Start[Odoo Request] --> Render[_render Method]
    Render --> Compile[_compile Method]
    Compile --> CompileNode[_compile_node]
    CompileNode --> Order[_directives_eval_order]
    Order --> LoopDirectives[_compile_directives Loop]
    LoopDirectives --> Dispatch[_compile_directive]
    Dispatch --> If[t-if]
    Dispatch --> For[t-foreach]
    Dispatch --> Out[t-out]
    Dispatch --> Field[t-field]
    LoopDirectives --> Static[_compile_static_node]
    Static --> Result[MarkupSafe Output]
```

The engine traverses the XML tree and processes each node. Static nodes yield their content directly, while dynamic nodes execute directive-specific logic.

Sources: [odoo/addons/base/models/ir_qweb.py:65-104](odoo/addons/base/models/ir_qweb.py#L65-L104)

## Template Directives

Directives are XML attributes prefixed with `t-`. They control the logic and output of the template.

### Core Directives

| Directive | Purpose | Description |
| :--- | :--- | :--- |
| `t-if` | Conditionals | Renders the element only if the expression evaluates to True. |
| `t-foreach` | Iteration | Loops over a collection. Requires a `t-as` attribute for the variable name. |
| `t-out` | Dynamic Output | Escapes and inserts the value of an expression. |
| `t-field` | Record Access | Renders a field value from an Odoo record using specific widgets. |
| `t-set` | Variable Binding | Assigns a value to a variable within the template scope. |
| `t-call` | Template Inclusion | Invokes another template and optionally passes parameters. |

Sources: [odoo/addons/base/models/ir_qweb.py:126-215](odoo/addons/base/models/ir_qweb.py#L126-L215)

### Iteration Variables
When using `t-foreach`, the engine automatically creates auxiliary variables based on the `t-as` value:
- `*_index`: Current iteration index.
- `*_first`: Boolean indicating the first item.
- `*_last`: Boolean indicating the last item.
- `*_size`: Total number of items in the collection.
- `*_parity`: String value 'odd' or 'even'.

Sources: [odoo/addons/base/models/ir_qweb.py:173-178](odoo/addons/base/models/ir_qweb.py#L173-L178), [odoo/addons/base/models/ir_qweb.py:1072-1088](odoo/addons/base/models/ir_qweb.py#L1072-L1088)

## Security and Sanitization

QWeb mitigates injection attacks by using `MarkupSafe` to escape dynamic content automatically.

### Character Escaping
The engine replaces characters with special meanings in HTML/XML with their corresponding entities. This ensures that untrusted user input displays as literal text rather than executable script.

Sources: [odoo/addons/base/models/ir_qweb.py:47-51](odoo/addons/base/models/ir_qweb.py#L47-L51)

### URL Protection
The engine validates `href` attributes during rendering. It blocks malicious schemes like `javascript:` unless they specifically match approved patterns such as `history.back()`.

Sources: [odoo/addons/base/models/ir_qweb.py:488-490](odoo/addons/base/models/ir_qweb.py#L488-L490), [odoo/addons/base/tests/test_ir_qweb.py:112-125](odoo/addons/base/tests/test_ir_qweb.py#L112-L125)

## Advanced Components

### QwebContent and Lazy Rendering
The `QwebContent` class wraps template snippets to be used as string values or fragments. It supports lazy loading; the snippet only renders when converted to a string or inserted into the document.

Sources: [odoo/addons/base/models/ir_qweb.py:643-655](odoo/addons/base/models/ir_qweb.py#L643-L655)

### Builder Extensions
The `html_builder` module extends the core QWeb engine with directives specifically for website building blocks.
- `t-snippet`: Defines a draggable building block.
- `t-install`: Suggests a module for installation when a snippet is selected.

Sources: [addons/html_builder/models/ir_qweb.py:15-25](addons/html_builder/models/ir_qweb.py#L15-L25), [addons/html_builder/models/ir_qweb.py:82-95](addons/html_builder/models/ir_qweb.py#L82-L95)

## Error Handling

When rendering fails, the engine generates a `QWebErrorInfo` object. This object contains the template reference, the specific XML path where the error occurred, and the generated Python code that triggered the exception.

Sources: [odoo/addons/base/models/ir_qweb.py:537-545](odoo/addons/base/models/ir_qweb.py#L537-L545), [odoo/addons/base/models/ir_qweb.py:613-633](odoo/addons/base/models/ir_qweb.py#L613-L633)

```mermaid
classDiagram
    class QWebError {
        +QWebErrorInfo qweb
    }
    class QWebErrorInfo {
        +str error
        +str template
        +int ref
        +str path
        +str element
        +list source
        +str surrounding
    }
    QWebError *-- QWebErrorInfo
```

Sources: [odoo/addons/base/models/ir_qweb.py:537-558](odoo/addons/base/models/ir_qweb.py#L537-L558)

## Conclusion
The QWeb Templating Engine provides Odoo with a high-performance, secure method for generating dynamic web content. By compiling XML templates into cached Python generators and enforcing strict character escaping, it ensures responsive and safe user interfaces across the platform.

Sources: [odoo/addons/base/models/ir_qweb.py:15-51](odoo/addons/base/models/ir_qweb.py#L15-L51)
