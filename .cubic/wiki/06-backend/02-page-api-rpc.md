---
title: "External API & RPC"
wiki_page_id: "page-api-rpc"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
- [skills/odoo-security/SKILL.md](skills/odoo-security/SKILL.md)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
- [README.md](README.md)
</details>

# External API & RPC

Odoo provides an External API and Remote Procedure Call (RPC) system that allows external applications to interact with the database. This system exposes Odoo models, fields, and methods over HTTP, enabling developers to integrate third-party software with the ERP suite.

The `api_doc` module generates dynamic documentation at the `/doc` URL by listing models and methods directly from the database. It includes a playground for running methods over HTTP and provides code examples in various programming languages.

Sources: [addons/api_doc/__manifest__.py:6-12](addons/api_doc/__manifest__.py#L6-L12), [README.md:14-23](README.md#L14-L23)

## Architecture and Exposure

Odoo exposes model methods to the External API based on their naming convention and decorators. Methods intended for external use are "public," while internal logic remains protected.

### Method Visibility and Security
The RPC system distinguishes between public and private methods to manage the attack surface.

*  **Public Methods:** Methods that do not start with an underscore (`_`) are generally callable via RPC. Developers must validate inputs for these methods as parameters cannot be trusted.
*  **Private Methods:** Methods starting with an underscore (`_`) are blocked from RPC calls by the `get_public_method` guard.
*  **Decorators:** The `@api.private` decorator explicitly prevents a method from being exposed via RPC, even if it has a public-style name.

Sources: [skills/odoo-security/SKILL.md:65-71](skills/odoo-security/SKILL.md#L65-L71), [skills/odoo-guidelines/SKILL.md:27](skills/odoo-guidelines/SKILL.md#L27)

### RPC Communication Flow
External requests interact with the Odoo ORM through controllers that handle authentication and data marshalling.

```mermaid
flowchart TD
    ExtApp[External Application] -->|HTTP Request| Controller[RPC Controller]
    Controller -->|Authentication| Auth[Auth System]
    Auth -->|Success| ModelCall[Model Method Call]
    ModelCall -->|Execute| ORM[Odoo ORM]
    ORM -->|Query| DB[(Database)]
    DB -->|Result| ORM
    ORM -->|Marshalling| Controller
    Controller -->|HTTP Response| ExtApp
```

The diagram shows the standard flow of an external request through the Odoo architecture.
Sources: [skills/odoo-security/SKILL.md:74-76](skills/odoo-security/SKILL.md#L74-L76), [addons/api_doc/__manifest__.py:9-11](addons/api_doc/__manifest__.py#L9-L11)

## API Documentation and Playground

The `api_doc` module provides developers with the tools to discover and test the External API.

| Component | Description |
| :--- | :--- |
| **Dynamic Docs** | Lists available models, fields, and methods based on the current database state. |
| **Playground** | An interactive interface to execute model methods over HTTP. |
| **Language Examples** | Code snippets in various languages illustrating how to connect and call methods. |
| **Route** | Accessible via the `/doc` URL. |

Sources: [addons/api_doc/__manifest__.py:6-12](addons/api_doc/__manifest__.py#L6-L12), [addons/api_doc/__manifest__.py:22](addons/api_doc/__manifest__.py#L22)

## Security Guidelines for RPC

Because RPC methods bypass standard UI-level checks, developers must implement specific security measures within the Python code.

### Input Validation
Every public method exposed to the RPC must treat arguments as untrusted. Developers should not rely on the caller to provide valid IDs or formatted data.

### Sudo and Privilege Escalation
Using `sudo()` within an RPC-callable method is a high-risk operation. It bypasses all access control rules. If `sudo()` is required:
1.  Whitelists keys from request parameters to prevent arbitrary writes.
2.  Ensures that `Command` payloads for x2many fields are whitelisted or restricted.
3.  Avoids using `sudo()` to mask access errors.

Sources: [skills/odoo-security/SKILL.md:83-93](skills/odoo-security/SKILL.md#L83-L93), [skills/odoo-security/SKILL.md:65-66](skills/odoo-security/SKILL.md#L65-L66)

### Access Control Layers
RPC interactions are governed by several security layers defined in the `security/` directory of modules.

```mermaid
graph TD
    RPC[RPC Call] --> Access[ir.model.access]
    Access -->|Grant/Deny| Rules[ir.rule]
    Rules -->|Row-level Filter| Fields[Field Groups]
    Fields -->|Column-level Filter| Execute[Method Execution]
```

This diagram represents the sequence of security checks performed during an RPC call.
Sources: [skills/odoo-security/SKILL.md:41-48](skills/odoo-security/SKILL.md#L41-L48), [skills/odoo-security/SKILL.md:50-53](skills/odoo-security/SKILL.md#L50-L53)

## Development Standards

When developing or reviewing External API components, Odoo follows specific house rules for consistency and performance.

*  **Naming:** Use the model's technical name in headers (e.g., `[IMP] base: ...`).
*  **Performance:** Batch ORM calls (like `create` or `search`) when processing data received via RPC to minimize database round trips.
*  **Review Process:** Reviews must judge RPC-callable methods on their merits, specifically hunting for edge cases like empty calls, multi-record calls, and concurrency.

Sources: [skills/odoo-git/SKILL.md:28-30](skills/odoo-git/SKILL.md#L28-L30), [skills/odoo-guidelines/SKILL.md:36](skills/odoo-guidelines/SKILL.md#L36), [skills/odoo-review/SKILL.md:55-60](skills/odoo-review/SKILL.md#L55-L60)

## Conclusion

The Odoo External API & RPC system enables flexible integration by dynamically exposing the database schema and model logic. By following strict naming conventions for private methods and utilizing the `api_doc` playground, developers can build secure and well-documented integrations with the Odoo platform.

Sources: [addons/api_doc/__manifest__.py:6-12](addons/api_doc/__manifest__.py#L6-L12), [skills/odoo-security/SKILL.md:65-71](skills/odoo-security/SKILL.md#L65-L71)
