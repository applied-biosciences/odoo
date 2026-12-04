---
title: "Security Policy"
wiki_page_id: "page-security"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [SECURITY.md](SECURITY.md)
- [skills/odoo-security/SKILL.md](skills/odoo-security/SKILL.md)
- [odoo/addons/base/models/ir_module.py](odoo/addons/base/models/ir_module.py)
- [addons/auth_password_policy/__manifest__.py](addons/auth_password_policy/__manifest__.py)
- [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
</details>

# Security Policy

The Security Policy defines the protocols for identifying, reporting, and mitigating vulnerabilities within the Odoo ecosystem. It covers supported software versions, responsible disclosure processes, and specific coding standards required to prevent common attack vectors like injection, cross-site scripting (XSS), and unauthorized access.

Odoo maintains a dedicated Security Team to handle private vulnerability reports and enforces strict architectural guidelines for addon development to ensure multi-tenant and data integrity safety.

## Supported Versions

Odoo provides security updates for specific major versions. Versions older than 16.0 are currently reached end-of-life for security support.

| Version | Supported |
| :--- | :--- |
| 19.0 | ✅ |
| 18.0 | ✅ |
| 17.0 | ✅ |
| 16.0 | ✅ |
| <=15.0 | ❌ |

Sources: [SECURITY.md:5-13](SECURITY.md#L5-L13)

## Vulnerability Reporting and Disclosure

Odoo follows a responsible disclosure process. You must share details of any security vulnerability privately with the Odoo Security Team.

### Reporting Process
1.  **Contact:** Use the [Odoo Security Report](https://www.odoo.com/security-report) page.
2.  **Documentation:** Provide text-based descriptions and a proof-of-concept (PoC) script. Avoid using screenshots or videos as primary evidence.
3.  **Details:** Include affected versions, reproduction steps, expected results, and actual results.

Sources: [SECURITY.md:15-28](SECURITY.md#L15-L28)

### Incident Response Flow
The following diagram illustrates the lifecycle of a security report from submission to resolution.

```mermaid
flowchart TD
    A[Researcher Finds Issue] --> B[Private Report to Security Team]
    B --> C{Validation}
    C -- Unrealistic/Low Impact --> D[Report Rejected]
    C -- Valid Vulnerability --> E[Incident Response Procedure]
    E --> F[Patch Development]
    F --> G[Forward-port Fix to Stable Branches]
    G --> H[Responsible Disclosure Announcement]
```

The diagram shows the transition from researcher identification to the internal Odoo incident response procedure. Sources: [SECURITY.md:15-38](SECURITY.md#L15-L38), [skills/odoo-git/SKILL.md:118-124](skills/odoo-git/SKILL.md#L118-L124)

## Access Control and Privileges

Odoo enforces security through `ir.access` rows and record rules. Sensitive operations must not be granted to broad groups like `base.group_everyone` or `base.group_portal`.

### Administrative Access Guard
The framework provides an `assert_log_admin_access` decorator to restrict model methods to administrators. This decorator logs both allowed and denied attempts, capturing the user login, ID, and remote origin address.

```python
def assert_log_admin_access[T](method: T, /) -> T:
    @functools.wraps(method)
    def check_and_log(self, *args, **kwargs):
        user = self.env.user
        if not self.env.is_admin():
            _logger.warning('DENY access to module.%s on %s to user %s ID #%s', *log_data)
            raise AccessDenied()
        _logger.info('ALLOW access to module.%s on %s to user %s #%s', *log_data)
        return method(self, *args, **kwargs)
```

Sources: [odoo/addons/base/models/ir_module.py:58-75](odoo/addons/base/models/ir_module.py#L58-L75)

### ORM Security Guidelines
*  **Avoid sudo():** Do not use `sudo()` to mask access errors. Whitelist keys when writing to records with elevated privileges to prevent attackers from pivoting into other models via `Command` payloads.
*  **Field-Level Access:** Use the `groups` attribute on fields (e.g., `groups="base.group_system"`) to hide sensitive data like API tokens from unauthorized users.
*  **Private Methods:** Prefix methods with `_` by default to prevent them from being called via RPC.

Sources: [skills/odoo-security/SKILL.md:46-64](skills/odoo-security/SKILL.md#L46-L64), [skills/odoo-security/SKILL.md:88-106](skills/odoo-security/SKILL.md#L88-L106)

## Injection Prevention

The policy mandates specific patterns to prevent data corruption and unauthorized data retrieval.

### SQL and Domain Injection
1.  **ORM Preference:** Use the Odoo ORM (e.g., `search()`, `_read_group()`) instead of raw SQL. Raw SQL bypasses access controls and `active` field handling.
2.  **Parameterization:** If raw SQL is necessary, use parameters (e.g., `%s`) or the `odoo.tools.SQL` wrapper. Never use string interpolation (`f-strings`, `.format()`).
3.  **Domain Construction:** Build domains using `fields.Domain` or bitwise operators (`&`, `|`). Do not concatenate user-provided lists, as this allows for domain injection.

Sources: [skills/odoo-security/SKILL.md:66-86](skills/odoo-security/SKILL.md#L66-L86)

### Cross-Site Scripting (XSS)
Odoo requires escaping data on its way into the Document Object Model (DOM).

| Environment | Safe Usage | Dangerous/Dead Code |
| :--- | :--- | :--- |
| **QWeb (Server)** | `t-out` (Escapes by default) | `t-raw` (Deprecated/Removed) |
| **Python** | `markupsafe.Markup` | Raw f-strings with HTML |
| **JavaScript/Owl** | `htmlEscape`, `t-out`, `markup` template tag | `innerHTML`, `insertAdjacentHTML` |

Sources: [skills/odoo-security/SKILL.md:120-136](skills/odoo-security/SKILL.md#L120-L136)

## Execution and File Safety

To prevent Remote Code Execution (RCE) and unauthorized file access, Odoo restricts standard Python functions.

*  **File Access:** Use `odoo.tools.file_open()` instead of the builtin `open()`. This confines access to addons paths and Odoo roots.
*  **Evaluation:** Never use `eval()` or `exec()`. Use `json.loads()` or `ast.literal_eval()` for data parsing. Use `odoo.tools.safe_eval` only for trusted, privileged users.
*  **Serialization:** Never use `pickle` for untrusted data; use `json` instead.
*  **Dynamic Access:** Use `record[name]` instead of `getattr()` or `setattr()` to prevent access to private attributes like `__globals__`.

Sources: [skills/odoo-security/SKILL.md:138-164](skills/odoo-security/SKILL.md#L138-L164)

## System Architecture for Security

Security is integrated into the module lifecycle and framework utilities.

```mermaid
classDiagram
    class IrModuleModule {
        +button_install()
        +button_uninstall()
        +button_upgrade()
        +check_external_dependencies()
        -assert_log_admin_access()
    }
    class SecurityPolicy {
        +check_password_policy()
        +consteq(a, b)
    }
    IrModuleModule --> SecurityPolicy : utilizes
```

The architecture ensures that module operations and sensitive comparisons are protected by administrative guards and constant-time algorithms. Sources: [odoo/addons/base/models/ir_module.py:126](odoo/addons/base/models/ir_module.py#L126), [addons/auth_password_policy/__manifest__.py](addons/auth_password_policy/__manifest__.py), [skills/odoo-security/SKILL.md:166-168](skills/odoo-security/SKILL.md#L166-L168)

Odoo implements `odoo.tools.consteq` for comparing secrets and tokens. This prevents timing attacks that leak information through early string comparison short-circuits.

Sources: [skills/odoo-security/SKILL.md:166-168](skills/odoo-security/SKILL.md#L166-L168)
