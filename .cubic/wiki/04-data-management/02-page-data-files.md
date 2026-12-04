---
title: "Data Files and XML"
wiki_page_id: "page-data-files"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [addons/sale/__manifest__.py](addons/sale/__manifest__.py)
- [addons/hr/data/hr_demo.xml](addons/hr/data/hr_demo.xml)
- [odoo/addons/base/data/ir_module_module.xml](odoo/addons/base/data/ir_module_module.xml)
- [addons/website/views/new_page_template_templates.xml](addons/website/views/new_page_template_templates.xml)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
- [addons/website_hr_recruitment/data/hr_job_demo.xml](addons/website_hr_recruitment/data/hr_job_demo.xml)
</details>

# Data Files and XML

Data files and XML serve as the primary mechanism for defining record content, user interface components, and module configurations in the Odoo framework. These files allow developers to declare database records, views, and templates in a structured format that the system loads during module installation or updates.

The scope of XML usage includes defining persistent business data, such as departments and job positions, as well as frontend elements like website snippets and QWeb templates. By centralizing these definitions in XML, the framework ensures consistency across different environments and facilitates the extension of existing modules through inheritance and overrides.

Sources: [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md), [addons/sale/__manifest__.py:12-42](addons/sale/__manifest__.py#L12-L42), [addons/hr/data/hr_demo.xml:1-10](addons/hr/data/hr_demo.xml#L1-L10)

## Module Manifest and Data Loading

The `__manifest__.py` file controls which XML and data files the system loads. It categorizes files into specific keys based on their intended use and when they should be processed.

### Manifest Data Categories

| Key | Description |
| :--- | :--- |
| `data` | List of XML, CSV, or SQL files loaded during module installation and updates. Defines security, views, and essential data. |
| `demo` | Files containing sample data used for testing or demonstration purposes. Only loaded if demo data is enabled for the database. |
| `assets` | Defines JavaScript, SCSS, and XML templates (Owl/QWeb) loaded in specific asset bundles for the web client. |

Sources: [addons/sale/__manifest__.py:16-52](addons/sale/__manifest__.py#L16-L52), [addons/api_doc/__manifest__.py:22-30](addons/api_doc/__manifest__.py#L22-L30)

### Loading Order
The order of files within the `data` list is critical because some records depend on others. For example, security groups must often exist before access rights (CSV) are defined, and base views must be defined before their inherited variants.

```mermaid
flowchart TD
    M[__manifest__.py] --> D[data List]
    M --> DE[demo List]
    D --> S[Security/Groups]
    S --> R[Record Data]
    R --> V[Views/Actions]
    V --> ME[Menus]
    DE --> DD[Demo Records]
```

The diagram shows the logical progression of data loading defined in the manifest.
Sources: [addons/sale/__manifest__.py:16-43](addons/sale/__manifest__.py#L16-L43)

## XML Record Structure

XML files use the `<record>` tag to instantiate model instances in the database. Each record requires a unique `id` (external ID) and a target `model`.

### Record Attributes and Fields
*  **id**: A string that uniquely identifies the record within the module.
*  **model**: The technical name of the Odoo model (e.g., `hr.employee`).
*  **field**: Nested tags that assign values to specific model attributes.

#### Field Evaluation Types
Fields can handle different data types through the `eval`, `ref`, and `type` attributes:
*  **ref**: References an existing record using its external ID.
*  **eval**: Executes a Python expression to calculate the value (e.g., `time.strftime`).
*  **type**: Specifies the content format, such as `html`, `bytes`, or `xml`.

Sources: [addons/hr/data/hr_demo.xml:13-25](addons/hr/data/hr_demo.xml#L13-L25), [addons/website_hr_recruitment/data/hr_job_demo.xml:4-15](addons/website_hr_recruitment/data/hr_job_demo.xml#L4-L15)

### Data Persistence (noupdate)
The `<data noupdate="1">` tag prevents the system from overwriting records during module updates. This is typically used for configuration or demo data that users might modify after installation.

Sources: [addons/hr/data/hr_demo.xml:3](addons/hr/data/hr_demo.xml#L3), [addons/project_todo/data/todo_template.xml:3](addons/project_todo/data/todo_template.xml#L3)

## QWeb Templates and Snippets

XML is used to define QWeb templates, which are used for rendering website content, reports, and UI snippets.

### Template Definition
The `<template>` tag defines a reusable HTML block. Templates can be called from other templates using the `t-call` directive or extended via inheritance.

```xml
<template id="s_faq_list" name="FAQ List">
    <section class="s_faq_list pt56 pb64">
        <div class="container">
            <h2 class="h3-fs">Need help?</h2>
            <p class="lead">Address common questions efficiently.</p>
        </div>
    </section>
</template>
```

Sources: [addons/website/views/snippets/s_faq_list.xml:4-10](addons/website/views/snippets/s_faq_list.xml#L4-L10), [addons/website/views/new_page_template_templates.xml:15-25](addons/website/views/new_page_template_templates.xml#L15-L25)

### XML Inheritance
Modules extend existing views or templates using the `inherit_id` attribute. The `<xpath>` tag identifies the specific location in the parent architecture to modify.

| Action | Description |
| :--- | :--- |
| `replace` | Substitutes the target element with new content. |
| `attributes` | Modifies the attributes (like class or style) of the target element. |
| `after` / `before` | Inserts new content relative to the target element. |

Sources: [addons/website/views/new_page_template_templates.xml:48-65](addons/website/views/new_page_template_templates.xml#L48-L65), [skills/odoo-review/SKILL.md:Reviewing Odoo code](skills/odoo-review/SKILL.md:Reviewing Odoo code)

## Function Calls in XML

The `<function>` tag executes model methods during the data loading process. This is often used for complex setup tasks that cannot be expressed purely through record declarations, such as generating dynamic templates or running post-installation logic.

```xml
<function model="ir.module.module" name="_generate_primary_snippet_templates">
    <value eval="[ref('base.module_website')]"/>
</function>
```

Sources: [addons/website/views/new_page_template_templates.xml:135-138](addons/website/views/new_page_template_templates.xml#L135-L138), [addons/hr/data/hr_demo.xml:331-338](addons/hr/data/hr_demo.xml#L331-L338)

## Conclusion

Data Files and XML provide a declarative layer for managing Odoo's database and interface. By utilizing external IDs and inheritance, the framework allows for a modular architecture where records can be safely referenced and modified across different modules without direct database manipulation. This system ensures that the application state remains reproducible and extensible.

Sources: [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md), [addons/sale/__manifest__.py](addons/sale/__manifest__.py)
