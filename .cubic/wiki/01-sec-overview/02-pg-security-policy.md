---
title: "Security Policy"
wiki_page_id: "pg-security-policy"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [SECURITY.md](SECURITY.md)
- [skills/odoo-security/SKILL.md](skills/odoo-security/SKILL.md)
- [odoo/addons/base/models/ir_module.py](odoo/addons/base/models/ir_module.py)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
</details>

# Security Policy

Odoo maintains a comprehensive security policy to protect its software, cloud infrastructure, and user data. The policy defines supported versions, vulnerability reporting procedures, and rigorous coding standards for developers to prevent common attack vectors.

The framework enforces security through multi-layered access controls, including group-based permissions (`ir.access.csv`), record-level rules, and field-level restrictions. Developers must follow specific house rules for Python, JavaScript, and XML to mitigate risks such as SQL injection, Cross-Site Scripting (XSS), and Cross-Site Request Forgery (CSRF).

Sources: [SECURITY.md:1-5](SECURITY.md#L1-L5), [skills/odoo-security/SKILL.md:1-25](skills/odoo-security/SKILL.md#L1-L25)

## Supported Versions

Odoo provides security updates for the four most recent major versions.

| Version | Supported |
| --- | --- |
| 19.0 | :white_check_mark: |
| 18.0 | :white_check_mark: |
| 17.0 | :white_check_mark: |
| 16.0 | :white_check_mark: |
| <=15.0 | :x: |

Sources: [SECURITY.md:7-15](SECURITY.md#L7-L15)

## Vulnerability Reporting and Disclosure

If you find a security vulnerability, report it privately to the Odoo Security Team. Include a text-based description and a proof-of-concept (PoC) script. Odoo prioritizes reports with a demonstrable impact on security and rejects unrealistic attack scenarios or non-qualifying issues.

### Incident Response Process

```mermaid
flowchart TD
    A[Researcher Finds Bug] --> B{Verify Impact}
    B -- Realistic --> C[Private Report to Odoo]
    B -- Unrealistic --> D[Report Rejected]
    C --> E[Security Team Audit]
    E --> F[Vulnerability Confirmed]
    F --> G[Internal Fix Developed]
    G --> H[Responsible Disclosure]
```

The diagram shows the lifecycle of a security report from initial discovery to internal resolution and disclosure.

Sources: [SECURITY.md:17-38](SECURITY.md#L17-L38)

## Access Control Framework

Access control in Odoo relies on three primary mechanisms: group permissions, record rules, and field-level security.

*  **Model Access:** Defined in `ir.access.csv`, these rows grant CRUD (Create, Read, Update, Delete) permissions to specific groups.
*  **Record Rules:** Domain restrictions that filter which records a user can see or modify within a model.
*  **Field Groups:** The `groups` attribute on a field definition restricts access to that specific field, even if the user has access to the model.

### Permission Audit Guidelines
Auditors must flag any `c/u/d` operations granted to `base.group_everyone`, `base.group_portal`, or `base.group_public`. Multi-company models require company restriction rows to ensure data isolation.

Sources: [skills/odoo-security/SKILL.md:38-55](skills/odoo-security/SKILL.md#L38-L55)

## Server-Side Security Standards

### Injection Prevention
To prevent SQL injection, use the Odoo ORM (`search`, `read_group`) whenever possible. If raw SQL is required via `cr.execute`, always parameterize the query using `%s` placeholders or the `odoo.tools.SQL` wrapper. Never interpolate strings using `.format()` or f-strings near SQL.

Sources: [skills/odoo-security/SKILL.md:76-85](skills/odoo-security/SKILL.md#L76-L85)

### Administrative Protection
Sensitive methods within the system, such as module installation or uninstallation, are protected by the `@assert_log_admin_access` decorator. This decorator verifies that the calling user has administrator privileges before allowing execution.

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

Sources: [odoo/addons/base/models/ir_module.py:73-88](odoo/addons/base/models/ir_module.py#L73-L88)

### Secure File and Data Handling
*  **File Access:** Use `odoo.tools.file_open()` instead of the builtin `open()`. This confines access to addons paths and prevents arbitrary file reads.
*  **Execution:** Avoid `eval()` and `exec()`. Use `json.loads()` or `ast.literal_eval()` for parsing.
*  **Comparison:** Use `odoo.tools.consteq` for comparing secrets to prevent timing attacks.

Sources: [skills/odoo-security/SKILL.md:120-149](skills/odoo-security/SKILL.md#L120-L149)

## Web and Frontend Security

### XSS Prevention
Odoo prevents Cross-Site Scripting (XSS) by escaping output by default. In QWeb, use `t-out` for rendering content. In JavaScript, avoid `innerHTML` and `insertAdjacentHTML` with untrusted data. If raw HTML is necessary, it must be wrapped in a `Markup` object in Python or use the `markup()` helper in Owl.

Sources: [skills/odoo-security/SKILL.md:104-118](skills/odoo-security/SKILL.md#L104-L118)

### Route Protection
Routes are secured via `auth` levels and CSRF (Cross-Site Request Forgery) tokens. 

| Requirement | Implementation |
| --- | --- |
| **State-changing actions** | Must use `methods=['POST']` |
| **CSRF Protection** | Keep `csrf=True` (default) for http routes |
| **Public exposure** | Use `auth='public'` or `auth='none'` only for non-sensitive data |

Sources: [skills/odoo-security/SKILL.md:95-102](skills/odoo-security/SKILL.md#L95-L102)

## Summary

The Odoo security policy integrates strict coding guidelines with a proactive vulnerability response procedure. By enforcing ORM usage, administrative decorators, and mandatory output escaping, the framework minimizes the risk of common web vulnerabilities. Developers and reviewers are expected to validate all changes against the `odoo-security` skill requirements to ensure continued system integrity.

Sources: [skills/odoo-security/SKILL.md:5-30](skills/odoo-security/SKILL.md#L5-L30), [skills/odoo-review/SKILL.md:15-30](skills/odoo-review/SKILL.md#L15-L30)
