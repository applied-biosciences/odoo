---
title: "Request Routing & HTTP"
wiki_page_id: "page-http-routing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [odoo/http/router.py](odoo/http/router.py)
- [odoo/http/server.py](odoo/http/server.py)
- [odoo/http/dispatcher.py](odoo/http/dispatcher.py)
- [odoo/addons/test_http/controllers.py](odoo/addons/test_http/controllers.py)
- [addons/website_forum/controllers/website_forum.py](addons/website_forum/controllers/website_forum.py)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
</details>

# Request Routing & HTTP

Request Routing & HTTP manage the lifecycle of web requests in Odoo. This system identifies the appropriate Python controller method to execute based on a URL path, handles user authentication, and ensures secure data transmission between the client and the server.

The architecture relies on the `@http.route` decorator to map URLs to controller methods. It supports multiple request types, including standard HTTP and JSON-RPC, and integrates with the Odoo ORM to provide database access within the request context.

## Controller Definition and Routing

Odoo controllers are Python classes that inherit from `odoo.http.Controller`. You must place these files in the `controllers/` directory of a module.
Sources: [skills/odoo-guidelines/SKILL.md:28](skills/odoo-guidelines/SKILL.md#L28), [odoo/addons/test_http/controllers.py:27](odoo/addons/test_http/controllers.py#L27)

### The @http.route Decorator
The `@http.route` decorator declares a method as an endpoint. It accepts a list of URL paths and various configuration parameters.
Sources: [odoo/addons/test_http/controllers.py:34-45](odoo/addons/test_http/controllers.py#L34-L45), [addons/website_forum/controllers/website_forum.py:82](addons/website_forum/controllers/website_forum.py#L82)

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `route` | list/string | The URL pattern(s) to match. Can include model placeholders like `<model("res.partner"):p>`. |
| `type` | string | Either `'http'` for standard requests or `'jsonrpc'` for JSON-RPC 2.0. |
| `auth` | string | Authentication requirement: `'none'`, `'public'`, `'user'`, or `'bearer'`. |
| `methods` | list | Restricted HTTP methods (e.g., `['GET', 'POST']`). |
| `csrf` | boolean | Enables or disables Cross-Site Request Forgery protection. Default is `True`. |
| `readonly` | bool/func | If True, the request uses a readonly database cursor. |
Sources: [odoo/addons/test_http/controllers.py:34-118](odoo/addons/test_http/controllers.py#L34-L118), [addons/website_forum/controllers/website_forum.py:82-200](addons/website_forum/controllers/website_forum.py#L82-L200)

### URL Pattern Matching
URLs can include dynamic parts. Odoo supports model converters that automatically fetch a record from the database based on its ID or slug.
Sources: [odoo/addons/test_http/controllers.py:118-125](odoo/addons/test_http/controllers.py#L118-L125), [addons/website_forum/controllers/website_forum.py:245-255](addons/website_forum/controllers/website_forum.py#L245-L255)

```mermaid
graph TD
    A[Incoming Request] --> B{Router}
    B --> C{Match static path?}
    C -- Yes --> D[Execute Controller]
    C -- No --> E{Match model pattern?}
    E -- Yes --> F[Fetch Record]
    F --> D
    E -- No --> G[404 Not Found]
```

This flowchart illustrates the logic Odoo uses to resolve a request path to a controller method.
Sources: [odoo/http/router.py](odoo/http/router.py), [odoo/addons/test_http/controllers.py:118](odoo/addons/test_http/controllers.py#L118)

## Authentication Modes

Odoo provides four distinct authentication levels for controller routes.

1.  **None (`auth='none'`)**: The request context does not include a database or user. It is used for system-level utilities.
2.  **Public (`auth='public'`)**: The request is associated with the 'Public' user of the database if no session exists.
3.  **User (`auth='user'`)**: The request requires a valid user session. If missing, it redirects to the login page.
4.  **Bearer (`auth='bearer'`)**: Uses OAuth2 Bearer tokens for authentication, typically for API integrations.
Sources: [odoo/addons/test_http/controllers.py:34-55](odoo/addons/test_http/controllers.py#L34-L55)

## Request Processing and Dispatching

The dispatcher manages the execution of the controller logic and the preparation of the response.

### Request Flow
When a request arrives, the server creates an `odoo.http.Request` object (accessed via `odoo.http.request`). The dispatcher then performs pre-dispatch checks, executes the route, and handles post-dispatch cleanup.
Sources: [odoo/http/dispatcher.py](odoo/http/dispatcher.py), [odoo/http/server.py](odoo/http/server.py)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as WSGI Server
    participant D as Dispatcher
    participant Ctrl as Controller
    participant DB as Database

    C->>S: GET /forum/1
    S->>D: Dispatch Request
    D->>DB: Initialize ORM (env)
    D->>Ctrl: question(forum, ...)
    Ctrl->>DB: env['forum.post'].search()
    DB-->>Ctrl: Recordset
    Ctrl-->>D: render('template_id', values)
    D-->>S: Response Object
    S-->>C: HTML / JSON
```

The sequence diagram shows the interaction between the client, server, dispatcher, and controller.
Sources: [odoo/http/dispatcher.py](odoo/http/dispatcher.py), [addons/website_forum/controllers/website_forum.py:270-280](addons/website_forum/controllers/website_forum.py#L270-L280)

### Response Types
Controllers return different types of responses based on the `type` parameter in `@http.route`:
*  **HTML**: Returned by `request.render(template, values)` or `request.make_response()`.
*  **JSON**: Returned by `request.make_json_response(data)` or directly returning a dictionary in `type='jsonrpc'` routes.
*  **Redirection**: Returned by `request.redirect(url)`.
Sources: [odoo/addons/test_http/controllers.py:90-110](odoo/addons/test_http/controllers.py#L90-L110), [addons/website_forum/controllers/website_forum.py:87-91](addons/website_forum/controllers/website_forum.py#L87-L91)

## Security and Exception Handling

### CSRF Protection
Odoo enforces CSRF tokens for `POST` requests on routes where `csrf=True`. This prevents malicious sites from executing actions on behalf of a logged-in user.
Sources: [odoo/addons/test_http/controllers.py:82-84](odoo/addons/test_http/controllers.py#L82-L84)

### Exception Management
Odoo provides decorators and context managers to handle and conceal errors:
*  `@replace_exceptions`: Replaces specific exceptions (e.g., `AccessError`) with a generic error like `404 Not Found`.
*  `@conceal_debug_traceback`: Suppresses detailed tracebacks in specific exception scenarios to prevent data leakage.
Sources: [odoo/addons/test_http/controllers.py:65-75](odoo/addons/test_http/controllers.py#L65-L75), [odoo/addons/test_http/controllers.py:215-230](odoo/addons/test_http/controllers.py#L215-L230)

### Session Management
The session stores persistent data for a user across requests. You can manually refresh a session's expiration using `touch(request.session)` or prevent saving changes with `save_session=False`.
Sources: [odoo/addons/test_http/controllers.py:195-205](odoo/addons/test_http/controllers.py#L195-L205)

## Conclusion

The Request Routing & HTTP system provides the bridge between web interactions and Odoo's business logic. By leveraging Werkzeug for routing and custom dispatchers for Odoo-specific features like ORM integration and multi-level authentication, it ensures that web requests are handled efficiently and securely. Developers use these components to build both user-facing websites and backend APIs.
