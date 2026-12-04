---
title: "Security and Access Control"
wiki_page_id: "pg-security-access-control"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skills/odoo-security/SKILL.md](skills/odoo-security/SKILL.md)
- [odoo/addons/base/models/ir_module.py](odoo/addons/base/models/ir_module.py)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [SECURITY.md](SECURITY.md)
- [skills/odoo-guidelines/guidelines/module_structure.md](skills/odoo-guidelines/guidelines/module_structure.md)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
</details>

# Security and Access Control

Odoo employs a multi-layered security architecture to protect data and system integrity. This system manages user permissions through access rights, record rules, and field-level security while providing framework-level protections against common web vulnerabilities like SQL injection and Cross-Site Scripting (XSS).

Sources: [skills/odoo-security/SKILL.md:1-20](skills/odoo-security/SKILL.md#L1-L20), [skills/odoo-guidelines/SKILL.md:20-40](skills/odoo-guidelines/SKILL.md#L20-L40)

## Access Rights and Groups

Access control in Odoo relies on `ir.access` records and security groups defined in XML. Security groups categorize users and define their broad permissions across the system. 

### Model-Level Access (`ir.access`)
Access rights define CRUD (Create, Read, Update, Delete) permissions for a specific model and group. If a model lacks a specific access row for a user's group, the system denies that operation by default. Developers must cover all CRUD operations that require restriction; for example, a restriction row covering only some operations leaves others governed by broader permission rows.

Sources: [skills/odoo-security/SKILL.md:40-52](skills/odoo-security/SKILL.md#L40-L52), [skills/odoo-guidelines/guidelines/module_structure.md:13-14](skills/odoo-guidelines/guidelines/module_structure.md#L13-L14)

### Field-Level Access
Fields use the `groups` attribute to restrict visibility and access.
*  **Sensitive Fields**: Use `groups="base.group_system"` for passwords or API tokens. 
*  **Absolute Restriction**: Use `groups=fields.NO_ACCESS` to hide a field even from administrators.
*  **Related Fields**: These are `sudo-computed` by default. You must set `related_sudo=False` on sensitive chains to prevent unauthorized data access through user-writable `Many2one` relations.

Sources: [skills/odoo-security/SKILL.md:54-66](skills/odoo-security/SKILL.md#L54-L66)

## ORM and Injection Protection

The Odoo Object-Relational Mapping (ORM) layer provides built-in protections against common injection attacks.

### SQL Injection Prevention
Direct cursor execution (`cr.execute`) bypasses access control and security checks. Developers must use ORM methods like `search()` or `_read_group()`. When raw SQL is unavoidable, you must use the `odoo.tools.SQL` wrapper or parameterize values to prevent interpolation via f-strings or `.format()`. Dynamic identifiers like table names must be validated using `SQL.identifier(name)`.

Sources: [skills/odoo-security/SKILL.md:78-87](skills/odoo-security/SKILL.md#L78-L87)

### Domain Injection
Domains must be built using `fields.Domain` objects (e.g., `domain &= Domain(...)`). Concatenating user-provided lists directly onto a security domain is forbidden as it allows users to inject logical operators like `|` to widen their access.

Sources: [skills/odoo-security/SKILL.md:89-92](skills/odoo-security/SKILL.md#L89-L92)

### Execution Flow for Admin Access
The system uses decorators to enforce administrative privileges on critical module operations.

```mermaid
flowchart TD
    Start[Call Module Method] --> AdminCheck{Is User Admin?}
    AdminCheck -- No --> Deny[Raise AccessDenied]
    AdminCheck -- Yes --> Log[Log Access Info]
    Log --> Execute[Execute Method]
    Deny --> End[End Request]
    Execute --> End
```

The `assert_log_admin_access` decorator checks if the calling user has administrator privileges using `user._is_admin()` and logs the login, ID, and origin.
Sources: [odoo/addons/base/models/ir_module.py:72-87](odoo/addons/base/models/ir_module.py#L72-L87)

## Sudo and Elevation

The `sudo()` method elevates privileges to the superuser, bypassing all access rights and record rules. 

*  **Risk Mitigation**: Sudo must never be used to mask access errors. Whitelist keys when writing raw request parameters under sudo to prevent "pivoting" privileges into other models via `Command` payloads.
*  **Private Methods**: Methods prefixed with `_` or decorated with `@api.private` are blocked from RPC calls. All public methods are callable via RPC with untrusted arguments, so they must validate inputs and avoid unnecessary `sudo()`.

Sources: [skills/odoo-security/SKILL.md:68-76](skills/odoo-security/SKILL.md#L68-L76), [skills/odoo-security/SKILL.md:94-106](skills/odoo-security/SKILL.md#L94-L106)

## Web and Controller Security

Controllers and web-facing routes require specific configurations to remain secure.

### Route Security Configuration
| Feature | Requirement | Source |
| :--- | :--- | :--- |
| **Authentication** | Match `auth` to exposure (`public`, `user`, or `none`). | [skills/odoo-security/SKILL.md:108-109](skills/odoo-security/SKILL.md#L108-L109) |
| **State Changes** | Use `methods=['POST']` for routes that write data. | [skills/odoo-security/SKILL.md:110-112](skills/odoo-security/SKILL.md#L110-L112) |
| **CSRF** | Keep `csrf=True` (default) for `type='http'` routes. | [skills/odoo-security/SKILL.md:110-113](skills/odoo-security/SKILL.md#L110-L113) |
| **JSON Routes** | Rely on JSON content-type protection as they lack tokens. | [skills/odoo-security/SKILL.md:112-113](skills/odoo-security/SKILL.md#L112-L113) |

### XSS Prevention
Odoo prevents Cross-Site Scripting by escaping content by default.
*  **QWeb/Server**: Use `t-out` for rendering; `t-raw` is deprecated and considered a security risk.
*  **HTML Building**: Wrap literals in `markupsafe.Markup`. Formatting user content in a `Markup` object auto-escapes it.
*  **JavaScript**: Avoid `innerHTML` and `insertAdjacentHTML`. Use `@web/core/utils/html` helpers or OWL `t-out`.

Sources: [skills/odoo-security/SKILL.md:118-131](skills/odoo-security/SKILL.md#L118-L131)

## File and Data Security

### System Access
*  **File Access**: Use `odoo.tools.file_open()` instead of the Python `open()` builtin. This confines access to addons paths, the Odoo root, and temporary directories.
*  **Serialization**: Never use `pickle` on untrusted data as it allows arbitrary code execution. Use `json` for data exchange.
*  **Evaluation**: Avoid `eval()` and `exec()`. Use `ast.literal_eval()` or `json.loads()` for parsing.

Sources: [skills/odoo-security/SKILL.md:133-138](skills/odoo-security/SKILL.md#L133-L138), [skills/odoo-security/SKILL.md:149-150](skills/odoo-security/SKILL.md#L149-L150), [skills/odoo-security/SKILL.md:162-163](skills/odoo-security/SKILL.md#L162-L163)

### Timing Attacks
Secrets and tokens must be compared in constant time using `odoo.tools.consteq`. Using standard `==` operators leaks information through timing differences caused by short-circuiting.

Sources: [skills/odoo-security/SKILL.md:165-167](skills/odoo-security/SKILL.md#L165-L167)

## Vulnerability Reporting
Users who find security issues should report them privately to the Odoo Security Team via the [Official Security Report Page](https://www.odoo.com/security-report). Reports should include text-based descriptions and proof-of-concept exploits.

Sources: [SECURITY.md:12-25](SECURITY.md#L12-L25)
