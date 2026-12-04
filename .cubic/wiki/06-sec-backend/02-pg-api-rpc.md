---
title: "External API & RPC"
wiki_page_id: "pg-api-rpc"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
- [skills/odoo-security/SKILL.md](skills/odoo-security/SKILL.md)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
</details>

# External API & RPC

Odoo provides External API and RPC (Remote Procedure Call) mechanisms to allow external systems to interact with the database, models, and business logic. These interfaces enable third-party applications to perform CRUD operations, execute model methods, and retrieve metadata such as model fields.

The system supports multiple protocols including XML-RPC and JSON-RPC. A dynamic documentation module, `api_doc`, provides a live playground at the `/doc` URL where developers can list models, explore fields, and run methods directly over HTTP with generated code examples.

Sources: [addons/api_doc/__manifest__.py:4-10](addons/api_doc/__manifest__.py#L4-L10), [skills/odoo-security/SKILL.md:46-51](skills/odoo-security/SKILL.md#L46-L51)

## RPC Architecture and Protocols

The RPC layer acts as a gateway between external requests and the internal Odoo ORM. It exposes public model methods to the network while enforcing standard authentication and session management.

### RPC Protocols
*  **JSON-RPC:** Utilized for modern web interactions. `jsonrpc` and `json2` routes do not use CSRF token checks by design, relying instead on the JSON content type for protection.
*  **XML-RPC:** A legacy protocol supported for broad compatibility with various programming languages.

Sources: [skills/odoo-security/SKILL.md:95-97](skills/odoo-security/SKILL.md#L95-L97), [addons/api_doc/__manifest__.py:8-10](addons/api_doc/__manifest__.py#L8-L10)

### RPC Execution Flow
When an external system calls an RPC method, the system follows this general flow:

```mermaid
flowchart TD
    Req[External Request] --> Route[Http Route Handler]
    Route --> Auth[Authentication Check]
    Auth --> MethodCheck{Public Method?}
    MethodCheck -- No --> Fail[Access Denied]
    MethodCheck -- Yes --> ORM[ORM Execution]
    ORM --> Response[Serialized Response]
    Response --> Req
```

The diagram shows the request lifecycle from external trigger to ORM execution.
Sources: [skills/odoo-security/SKILL.md:46-51](skills/odoo-security/SKILL.md#L46-L51), [skills/odoo-security/SKILL.md:94-98](skills/odoo-security/SKILL.md#L94-L98)

## Model Exposure and Security

Security is the primary concern for External APIs. The framework distinguishes between private methods and those accessible via RPC.

### Method Accessibility
By default, the framework protects model methods from external calls. The RPC guard (`get_public_method`) enforces the following rules:
*  **Private Methods:** Names prefixed with an underscore (`_`) are blocked from RPC calls.
*  **Explicit Privacy:** Methods decorated with `@api.private` are unreachable via RPC.
*  **Public Methods:** Only methods without an underscore prefix are callable, and they must still validate untrusted input.

Sources: [skills/odoo-security/SKILL.md:46-51](skills/odoo-security/SKILL.md#L46-L51)

### Field-Level Security
External APIs respect field-level access controls. The `groups` attribute on a field definition removes it from `fields_get` results and prevents unauthorized read/write attempts via RPC. Sensitive fields, such as API tokens or passwords, are often restricted to `base.group_system` or set to `fields.NO_ACCESS` to prevent exposure via `search_read` calls.

Sources: [skills/odoo-security/SKILL.md:32-37](skills/odoo-security/SKILL.md#L32-L37)

## API Documentation and Playground

The `api_doc` module provides a dynamic interface for developers to explore the available API surface.

| Feature | Description |
| --- | --- |
| **Model Listing** | Dynamically lists all models available in the current database. |
| **Field Exploration** | Displays field names, types, and attributes for selected models. |
| **HTTP Playground** | Allows developers to execute model methods directly from the browser. |
| **Code Examples** | Generates snippets in various programming languages for RPC calls. |

Sources: [addons/api_doc/__manifest__.py:4-10](addons/api_doc/__manifest__.py#L4-L10)

## Security Audit Guidelines for APIs

Architects and developers must audit RPC-callable methods to prevent common vulnerabilities.

### Sudo and Privilege Escalation
The `sudo()` method is a high-risk construct in External APIs. Developers must ensure that `sudo()` is never used to mask access errors. In controllers or public methods, request parameters must be whitelisted before being passed to a `sudo()` operation to prevent attackers from writing to arbitrary fields.

Sources: [skills/odoo-security/SKILL.md:65-71](skills/odoo-security/SKILL.md#L65-L71)

### Constant Time Comparison
When validating external secrets or tokens during an API call, you must use `odoo.tools.consteq` instead of the standard `==` operator. This prevents timing attacks that could leak secret lengths or contents through response time variations.

Sources: [skills/odoo-security/SKILL.md:126-128](skills/odoo-security/SKILL.md#L126-L128)

### Complex Object Returns
Public model methods should not return "rich" or complex objects (e.g., database handles or file descriptors). While these objects might die during RPC marshalling, they remain a vector for internal exploitation if called via server actions or other internal execution contexts.

Sources: [skills/odoo-security/SKILL.md:115-121](skills/odoo-security/SKILL.md#L115-L121)

## Conclusion

The External API and RPC systems provide powerful integration capabilities by exposing the Odoo ORM to external consumers. The security of these interfaces relies on strict method naming conventions, field-level group restrictions, and rigorous input validation within public-facing methods. The `api_doc` module further assists integration by providing a live, searchable index of the available API surface.

Sources: [addons/api_doc/__manifest__.py:4-10](addons/api_doc/__manifest__.py#L4-L10), [skills/odoo-security/SKILL.md:46-51](skills/odoo-security/SKILL.md#L46-L51)
