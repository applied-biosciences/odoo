---
title: "Security and Access Control"
wiki_page_id: "page-access-control"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skills/odoo-security/SKILL.md](skills/odoo-security/SKILL.md)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [SECURITY.md](SECURITY.md)
- [odoo/addons/base/models/ir_module.py](odoo/addons/base/models/ir_module.py)
- [skills/odoo-guidelines/guidelines/module_structure.md](skills/odoo-guidelines/guidelines/module_structure.md)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
</details>

# Security and Access Control

Odoo implements a multi-layered security architecture to protect data and system integrity. The framework manages access through model-level permissions, record-level rules, field-level restrictions, and secure coding patterns to prevent common vulnerabilities like SQL injection and Cross-Site Scripting (XSS).

The primary goal of the security system is to ensure that users only interact with data they are authorized to access. This is achieved by combining group-based permissions (`ir.model.access`) with domain-based record rules and framework-level guards on RPC calls and raw database operations.

## Core Access Control Mechanics

Access control in Odoo is primarily managed through two mechanisms: Access Rights and Record Rules. Access Rights define whether a group can perform CRUD (Create, Read, Update, Delete) operations on a specific model. Record Rules further restrict these operations to specific subsets of records based on domains.

### Model-Level Access (`ir.model.access`)
Access rights are defined in `security/ir.access.csv` files. Each row maps a model to a group and specifies permissions for read, write, create, and unlink operations.
Sources: [skills/odoo-guidelines/guidelines/module_structure.md](skills/odoo-guidelines/guidelines/module_structure.md), [skills/odoo-security/SKILL.md:46-56](skills/odoo-security/SKILL.md#L46-L56)

### Field-Level Access
Fields can be restricted using the `groups` attribute. This removes the field from views, prevents it from appearing in `fields_get` results, and raises an error on explicit read or write attempts.
Sources: [skills/odoo-security/SKILL.md:58-64](skills/odoo-security/SKILL.md#L58-L64)

| Component | Definition Location | Purpose |
| :--- | :--- | :--- |
| **Access Rights** | `security/ir.access.csv` | Define global CRUD permissions per model/group. |
| **Security Groups** | `security/<module>_security.xml` | Categorize users and assign them to roles. |
| **Field Groups** | Python Model Definition | Restrict specific fields to privileged users. |
| **Record Rules** | XML Data Files | Apply domain filters to restrict record access. |

Sources: [skills/odoo-guidelines/guidelines/module_structure.md](skills/odoo-guidelines/guidelines/module_structure.md), [skills/odoo-security/SKILL.md:46-64](skills/odoo-security/SKILL.md#L46-L64)

## Security Architecture Flow

The following diagram illustrates how a user request passes through various security layers before reaching the database.

```mermaid
flowchart TD
    A[User Request] --> B{RPC Guard}
    B -- Public Method? --> C{Authentication}
    B -- Private Method? --> D[Access Denied]
    C -- Valid Session? --> E{Model Access}
    E -- Has CRUD Permission? --> F{Record Rules}
    F -- Record in Domain? --> G{Field Access}
    G -- User in Field Group? --> H[Execute Operation]
    H --> I[(Database)]
```

The framework checks if the method is public (not prefixed with `_`) before verifying the user's session and specific model/record permissions. 
Sources: [skills/odoo-security/SKILL.md:73-82](skills/odoo-security/SKILL.md#L73-L82), [odoo/addons/base/models/ir_module.py:75-89](odoo/addons/base/models/ir_module.py#L75-L89)

## Server-Side Security Safeguards

### Preventing SQL Injection
Odoo mandates the use of the ORM for database interactions. If raw SQL is necessary via `cr.execute`, you must use parameterized queries or the `odoo.tools.SQL` wrapper. Never use string interpolation (f-strings, `%`, or `.format`) with SQL strings.
Sources: [skills/odoo-security/SKILL.md:84-93](skills/odoo-security/SKILL.md#L84-L93)

### Method Privacy and RPC
By default, all public model methods are callable via RPC. To reduce the attack surface:
*  Prefix internal methods with an underscore (`_`).
*  Use the `@api.private` decorator to block RPC access for public-named methods.
*  The `get_public_method` guard blocks access to classmethods, staticmethods, and underscored names.
Sources: [skills/odoo-security/SKILL.md:73-82](skills/odoo-security/SKILL.md#L73-L82)

### The `sudo()` Risk
The `sudo()` method elevates privileges to the superuser, bypassing all access controls. You must avoid using `sudo()` to mask access errors. When using it, you must ensure no attacker-controlled input influences the search domain, record IDs, or field values.
Sources: [skills/odoo-security/SKILL.md:100-112](skills/odoo-security/SKILL.md#L100-L112)

### Administrative Access Guard
The framework provides an `assert_log_admin_access` decorator to protect sensitive administrative operations. It verifies if the user has administrator privileges and logs the attempt.

```python
def assert_log_admin_access[T](method: T, /) -> T:
    @functools.wraps(method)
    def check_and_log(self, *args, **kwargs):
        user = self.env.user
        if not self.env.is_admin():
            _logger.warning('DENY access to module.%s...', method.__name__)
            raise AccessDenied()
        _logger.info('ALLOW access to module.%s...', method.__name__)
        return method(self, *args, **kwargs)
```

Sources: [odoo/addons/base/models/ir_module.py:75-89](odoo/addons/base/models/ir_module.py#L75-L89)

## Web and Injection Protection

### XSS Prevention
Odoo uses a "secure by default" rendering engine. In QWeb templates, `t-out` escapes content automatically. In JavaScript, developers must avoid `innerHTML` and `markup()` on untrusted strings. To render raw HTML safely, you must use the `Markup` (Python) or `markup` (JS) wrappers on trusted literals only.
Sources: [skills/odoo-security/SKILL.md:120-134](skills/odoo-security/SKILL.md#L120-L134)

### CSRF Protection
Every state-changing request (POST/PUT/DELETE) must include a CSRF token. Odoo automatically checks this token for `type='http'` routes unless explicitly disabled with `csrf=False`. Developers must include the CSRF token in custom templates using `<input type="hidden" name="csrf_token" t-att-value="request.csrf_token()"/>`.
Sources: [skills/odoo-security/SKILL.md:114-118](skills/odoo-security/SKILL.md#L114-L118)

## Vulnerability Reporting

Odoo maintains a strict security policy for reporting issues. Vulnerabilities should be shared privately through the official Security Team contact point. 

| Supported Versions | Status |
| :--- | :--- |
| 19.0 | Supported |
| 18.0 | Supported |
| 17.0 | Supported |
| 16.0 | Supported |
| <= 15.0 | End of Life |

Sources: [SECURITY.md:1-20](SECURITY.md#L1-L20)

## Summary
The security system relies on layered defense. It starts with a strict file structure where security definitions reside in the `security/` directory. It extends to the Python layer where the ORM enforces model and record access. Finally, coding guidelines ensure that developers avoid dangerous patterns like `eval()`, unparameterized SQL, and over-utilization of `sudo()`.
Sources: [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md), [skills/odoo-security/SKILL.md](skills/odoo-security/SKILL.md)
