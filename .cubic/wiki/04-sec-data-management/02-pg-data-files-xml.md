---
title: "Data Files and XML"
wiki_page_id: "pg-data-files-xml"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [addons/website/views/new_page_template_templates.xml](addons/website/views/new_page_template_templates.xml)
- [addons/website_hr_recruitment/data/hr_job_demo.xml](addons/website_hr_recruitment/data/hr_job_demo.xml)
- [addons/hr/data/hr_demo.xml](addons/hr/data/hr_demo.xml)
- [odoo/addons/base/data/ir_module_module.xml](odoo/addons/base/data/ir_module_module.xml)
- [addons/sale/__manifest__.py](addons/sale/__manifest__.py)
- [addons/website_forum/data/forum_forum_template_faq.xml](addons/website_forum/data/forum_forum_template_faq.xml)
</details>

# Data Files and XML

Data files and XML structures serve as the primary mechanism for defining Odoo's business objects, views, and initial configurations. These files allow developers to declare database records, user interface components, and module metadata in a structured, readable format.

The system processes these files during module installation or updates to synchronize the database state with the definitions provided in the XML. This includes creating new records, updating existing ones, and establishing relationships between different models.

## Module Manifest and Data Loading

The `__manifest__.py` file acts as the entry point for a module. It lists all XML data files that the system must load. The order of files in the `data` list is critical because the system resolves XML ID references sequentially.

### Data File Categories

Modules categorize XML files based on their purpose:

| Category | Typical Directory | Description |
| :--- | :--- | :--- |
| **Security** | `security/` | Contains access rights (`ir.model.access`) and record rules. |
| **Data** | `data/` | Defines initial or demonstration data for models. |
| **Views** | `views/` | Defines the UI, including forms, lists, and kanban views. |
| **Reports** | `report/` | Contains QWeb report templates and actions. |

Sources: [addons/sale/__manifest__.py:1-40](addons/sale/__manifest__.py#L1-L40), [skills/odoo-guidelines/SKILL.md:40-60](skills/odoo-guidelines/SKILL.md#L40-L60)

### Loading Sequence
The following diagram illustrates the flow from the manifest to database record creation:

```mermaid
flowchart TD
    Manifest[__manifest__.py] --> DataList[Data List]
    Manifest --> DemoList[Demo List]
    DataList --> FileLoader[XML Loader]
    DemoList --> FileLoader
    FileLoader --> Parser[Tag Parser]
    Parser --> RecordCreation[DB Record Creation]
    Parser --> FunctionCall[Python Function Call]
```

The XML loader parses tags like `<record>` and `<function>` to transform XML definitions into ORM operations.
Sources: [addons/sale/__manifest__.py:19-53](addons/sale/__manifest__.py#L19-L53), [addons/website/views/new_page_template_templates.xml:138-144](addons/website/views/new_page_template_templates.xml#L138-L144)

## XML Record Structure

The `<record>` tag defines a single database record. It requires an `id` (XML ID) and a `model` (technical name of the Odoo model).

### Field Definitions
Inside a record, `<field>` tags define values for specific columns. Odoo supports various field types and value assignment methods:

*  **Plain Text/Eval:** Direct values or Python evaluations.
*  **References:** Using `ref` to link to other records via their XML IDs.
*  **HTML/QWeb:** Embedding rich content using `type="html"`.
*  **Commands:** Using `eval` with the `Command` class to manage many-to-many or one-to-many relationships (e.g., `Command.set`).

```xml
<record id="employee_admin" model="hr.employee">
    <field name="name" eval="obj(ref('base.partner_admin')).name" model="res.partner"/>
    <field name="department_id" ref="dep_administration"/>
    <field name="category_ids" eval="[Command.set([ref('employee_category_4')])]"/>
</record>
```

Sources: [addons/hr/data/hr_demo.xml:13-22](addons/hr/data/hr_demo.xml#L13-L22), [addons/hr/data/hr_demo.xml:193-195](addons/hr/data/hr_demo.xml#L193-L195)

## View and Template Inheritance

Odoo utilizes XML to define both database-driven views and QWeb templates for website rendering. Inheritance allows modules to modify existing views without duplicating code.

### Primary vs. Extension Inheritance
XML definitions support two main inheritance patterns:
1.  **Extension:** Modifies an existing view using XPath expressions.
2.  **Primary:** Creates a new view based on an existing one, indicated by `primary="True"`.

### XPath Operations
Developers use `<xpath>` to target specific nodes in a parent view. Common actions include:
*  `attributes`: Modifies properties like `class` or `style`.
*  `replace`: Swaps a node with new content.
*  `after` / `before`: Inserts nodes relative to the target.

```mermaid
graph TD
    BaseView[Base View/Template] --> ExtView[Extension View]
    BaseView --> PrimView[Primary View]
    ExtView -- Modifies --> BaseView
    PrimView -- Copies --> BaseView
    PrimView -- Applies XPath --> NewRecord[New Record]
```

Inheritance must anchor on names rather than position to ensure stability during updates.
Sources: [addons/website/views/new_page_template_templates.xml:45-70](addons/website/views/new_page_template_templates.xml#L45-L70), [skills/odoo-guidelines/SKILL.md:63](skills/odoo-guidelines/SKILL.md#L63)

## Advanced XML Features

### Data Protection with `noupdate`
The `<data>` tag can include the `noupdate="1"` attribute. If this is set, the system loads the records only during the initial module installation. Subsequent module updates will not overwrite manual changes made to these records in the database.

Sources: [addons/hr/data/hr_demo.xml:3](addons/hr/data/hr_demo.xml#L3), [addons/website_customer/data/res_partner_demo.xml:3](addons/website_customer/data/res_partner_demo.xml#L3)

### Function Execution
The `<function>` tag allows the XML loader to execute Python methods during the loading process. This is useful for complex data generation that cannot be expressed purely in XML.

```xml
<function model="ir.module.module" name="_generate_primary_snippet_templates">
    <value eval="[ref('base.module_website')]"/>
</function>
```

Sources: [addons/website/views/new_page_template_templates.xml:138-141](addons/website/views/new_page_template_templates.xml#L138-L141)

### Summary of Key Tags
| Tag | Purpose |
| :--- | :--- |
| `<odoo>` | The root element of every Odoo XML data file. |
| `<record>` | Declares a new database record for a specific model. |
| `<field>` | Sets the value of a specific field on a record. |
| `<template>` | Defines a QWeb template, typically for website views. |
| `<function>` | Invokes a model method with specified arguments. |

Sources: [addons/website_hr_recruitment/data/hr_job_demo.xml:1-10](addons/website_hr_recruitment/data/hr_job_demo.xml#L1-L10), [addons/website_forum/data/forum_forum_template_faq.xml:1-8](addons/website_forum/data/forum_forum_template_faq.xml#L1-L8)

## Conclusion

Data files and XML are fundamental to Odoo module development, enabling a declarative approach to database and UI configuration. By following structured inheritance patterns and leveraging advanced tags like `<function>` and `noupdate`, developers ensure that modules are extensible, maintainable, and robust across different versions.
