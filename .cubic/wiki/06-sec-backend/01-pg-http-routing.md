---
title: "Request Routing & HTTP"
wiki_page_id: "pg-http-routing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/website_forum/controllers/website_forum.py](addons/website_forum/controllers/website_forum.py)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
- [README.md](README.md)
</details>

# Request Routing & HTTP

Request Routing & HTTP defines the mechanism by which Odoo maps incoming web requests to specific Python controller methods. This system handles URL pattern matching, user authentication, data validation, and response generation for both standard web pages and JSON-RPC APIs.

The routing system centers around the `http` module and the `@http.route` decorator. It allows modules to expose public or private endpoints, manage session state, and integrate with Odoo's website features such as sitemaps and SEO tools.
Sources: [addons/website_forum/controllers/website_forum.py](addons/website_forum/controllers/website_forum.py), [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)

## Controller Implementation

Controllers organize logic for specific features into classes inheriting from `odoo.http.Controller` or existing controller classes like `WebsiteProfile`. They reside within the `controllers/` directory of an addon. 
Sources: [addons/website_forum/controllers/website_forum.py:27](addons/website_forum/controllers/website_forum.py#L27), [skills/odoo-guidelines/SKILL.md:27](skills/odoo-guidelines/SKILL.md#L27)

### The @http.route Decorator
The `@http.route` decorator registers a method as a handler for specific URL patterns. It configures the behavior of the HTTP request, including routing priorities and data formats.

```mermaid
graph TD
    A[Incoming Request] --> B{Router Matches URL?}
    B -- No --> C[404 Not Found]
    B -- Yes --> D{Verify Authentication}
    D -- Unauthorized --> E[Redirect to Login]
    D -- Authorized --> F[Execute Controller Method]
    F --> G[Return http.Response or JSON]
```

The diagram shows the decision flow from an incoming request to the execution of a controller method based on route registration.
Sources: [addons/website_forum/controllers/website_forum.py:82-125](addons/website_forum/controllers/website_forum.py#L82-L125)

## Route Configuration Parameters

Routes utilize several parameters to define access and behavior:

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `route` | list/string | The URL pattern(s) to match. Can include dynamic placeholders. |
| `type` | string | `http` for standard web requests or `jsonrpc` for API calls. |
| `auth` | string | `public` (anyone), `user` (logged in users), or `none` (no environment). |
| `website` | boolean | Set to `True` to enable website-specific context and themes. |
| `methods` | list | Restricted HTTP verbs (e.g., `['POST']`). |
| `sitemap` | bool/func | Controls if the route appears in the generated sitemap.xml. |

Sources: [addons/website_forum/controllers/website_forum.py:82-126](addons/website_forum/controllers/website_forum.py#L82-L126)

## URL Patterns and Parameter Binding

Odoo supports dynamic URL mapping through placeholders. The system automatically fetches database records when parameters use the `model()` converter.

### Dynamic Mapping Example
The forum controller uses this to bind a forum ID and a question ID directly to ORM objects:
`@http.route('/forum/<model("forum.forum"):forum>/<model("forum.post"):question>', ...)`

This pattern ensures that:
1. The router extracts the ID from the URL.
2. The system browses the corresponding recordset.
3. The method receives instances of `forum.forum` and `forum.post`.
Sources: [addons/website_forum/controllers/website_forum.py:274-275](addons/website_forum/controllers/website_forum.py#L274-L275)

### Sequence of Question Access

```mermaid
sequenceDiagram
    participant User as Browser
    participant Router as Odoo Router
    participant Controller as WebsiteForum
    participant DB as Postgres
    User->>Router: GET /forum/1/question/5
    Router->>Controller: question(forum_id=1, question_id=5)
    Controller->>DB: Fetch records
    DB-->>Controller: Recordsets
    Controller->>Controller: can_view check
    Controller-->>User: Render HTML Response
```

This sequence illustrates how a dynamic URL leads to record fetching and access validation before rendering.
Sources: [addons/website_forum/controllers/website_forum.py:274-285](addons/website_forum/controllers/website_forum.py#L274-L285)

## Sitemap and SEO Integration

Controller methods can define sitemap logic to assist search engines. The `sitemap` parameter in `@http.route` accepts a boolean or a function that yields relevant locations.
Sources: [addons/website_forum/controllers/website_forum.py:75-81](addons/website_forum/controllers/website_forum.py#L75-L81)

- **Sitemap Functions**: These functions take `env`, `rule`, and `qs` (query string) to generate dictionary objects containing `loc` (location) and `lastmod`.
- **Filtering**: Sitemap logic often filters by `website_domain()` to ensure only relevant content for the current site appears.
Sources: [addons/website_forum/controllers/website_forum.py:255-265](addons/website_forum/controllers/website_forum.py#L255-L265)

## Security and Best Practices

Odoo enforces strict guidelines for controller development to prevent security vulnerabilities and performance bottlenecks.

### Access Control
- **Manual Checks**: Controller methods must manually verify record-level access if the URL binding does not suffice. For example, the forum controller checks `question.can_view` and user karma before rendering.
- **CSRF Protection**: POST requests are protected against Cross-Site Request Forgery by default unless explicitly disabled.
Sources: [addons/website_forum/controllers/website_forum.py:279-285](addons/website_forum/controllers/website_forum.py#L279-L285), [skills/odoo-review/SKILL.md:21](skills/odoo-review/SKILL.md#L21)

### Guidelines
- **Logic Placement**: Keep controller methods thin. Move complex business logic into model methods.
- **Sudo Usage**: Use `sudo()` sparingly within controllers. Only use it when a public user requires specific elevated access to non-sensitive fields.
- **API Documentation**: Publicly accessible routes should be documented. The `/doc` URL provides dynamic documentation for developers.
Sources: [skills/odoo-guidelines/SKILL.md:27](skills/odoo-guidelines/SKILL.md#L27), [addons/api_doc/__manifest__.py:11](addons/api_doc/__manifest__.py#L11)

## Response Generation

Controllers return various response types handled by the Odoo request object:

1.  **Template Rendering**: `request.render("template_xml_id", values)` generates HTML using QWeb.
2.  **Redirection**: `request.redirect("/new-url", code=302)` moves the user to a different path.
3.  **JSON Response**: Methods with `type='jsonrpc'` return dictionaries that the system serializes to JSON.
4.  **Raw Response**: `request.make_response(data, headers)` provides direct control over the HTTP output.

Sources: [addons/website_forum/controllers/website_forum.py:88-120, 203-206](addons/website_forum/controllers/website_forum.py#L88-L120)

The Request Routing & HTTP system facilitates the modular architecture of Odoo by allowing addons to register endpoints that seamlessly interact with the database and frontend templates while maintaining security and SEO standards.
