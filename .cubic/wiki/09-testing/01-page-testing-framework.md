---
title: "Testing Framework & CI"
wiki_page_id: "page-testing-framework"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
- [addons/api_doc/tests/test_doc.py](addons/api_doc/tests/test_doc.py)
- [addons/api_doc/static/tests/api_doc.test.js](addons/api_doc/static/tests/api_doc.test.js)
- [addons/website/static/tests/interactions/snippets/faq_horizontal.test.js](addons/website/static/tests/interactions/snippets/faq_horizontal.test.js)
- [addons/website_forum/static/tests/interactions/website_forum_editor.test.js](addons/website_forum/static/tests/interactions/website_forum_editor.test.js)
</details>

# Testing Framework & CI

The Odoo testing framework provides tools to verify server-side Python logic and client-side JavaScript behavior. It ensures code quality through automated execution during installation or via Continuous Integration (CI) systems. The framework mandates that every bug fix includes a reproduction test when possible.

Sources: [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md), [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)

## Python Testing

Python tests reside in the `tests/` directory of an addon. They validate ORM operations, controllers, and business logic.

### Test Configuration and Execution
Tests use the `@tagged` decorator to control execution timing. Common tags include `at_install` and `post_install`. Developers use `HttpCase` and its variants, such as `HttpCaseWithUserDemo`, to test web-based features and controller endpoints.

Sources: [addons/api_doc/tests/test_doc.py:22-26](addons/api_doc/tests/test_doc.py#L22-L26), [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)

### Server-Side Validation Flow
The server-side test flow involves setting up class data, authenticating users, and making requests to internal endpoints.

```mermaid
graph TD
    A[Start Test Class] --> B[setUpClass: Prepare Data]
    B --> C[Authenticate User]
    C --> D[Execute url_open/RPC]
    D --> E{Verify Response}
    E -->|Status 200| F[Assert JSON/HTML Content]
    E -->|Status 403| G[Verify Access Rights Error]
```

This diagram represents the typical lifecycle of a Python HTTP test case.
Sources: [addons/api_doc/tests/test_doc.py:27-58](addons/api_doc/tests/test_doc.py#L27-L58)

## JavaScript Testing (Hoot)

The Odoo web framework uses the Hoot library for testing JavaScript code under `static/tests/`. It focuses on Owl components, DOM interactions, and RPC mocking.

### Core Testing Components
Hoot tests utilize specific helpers to simulate a browser environment:
- **mountWithCleanup**: Renders a component and ensures it is destroyed after the test.
- **onRpc**: Intercepts and mocks server calls.
- **patchWithCleanup**: Overrides global objects or component methods safely.
- **contains**: Locates elements and triggers actions like `click` or `edit`.

Sources: [addons/api_doc/static/tests/api_doc.test.js:14-36](addons/api_doc/static/tests/api_doc.test.js#L14-L36), [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)

### Interaction Testing
Interaction tests verify snippet behavior, such as scrolling effects or editor visibility based on user permissions (karma).

| Helper Function | Purpose |
| --- | --- |
| `startInteractions` | Initializes snippet animations and event listeners. |
| `setupInteractionWhiteList` | Restricts interactions to specific modules for isolation. |
| `resize` | Simulates different screen widths (Mobile vs Desktop). |
| `press` | Simulates keyboard shortcuts (e.g., `alt+l`, `escape`). |

Sources: [addons/website/static/tests/interactions/snippets/faq_horizontal.test.js:1-15](addons/website/static/tests/interactions/snippets/faq_horizontal.test.js#L1-L15), [addons/api_doc/static/tests/api_doc.test.js:189-220](addons/api_doc/static/tests/api_doc.test.js#L189-L220), [addons/website_forum/static/tests/interactions/website_forum_editor.test.js:25-38](addons/website_forum/static/tests/interactions/website_forum_editor.test.js#L25-L38)

### Client-Side Test Execution Flow

```mermaid
sequenceDiagram
    participant T as Test Runner
    participant H as Hoot Environment
    participant C as Owl Component
    participant M as Mock Server

    T->>H: setupMockModel()
    H->>M: Register onRpc handlers
    T->>H: mountWithCleanup(Component)
    H->>C: Initialize & Render
    C->>M: RPC Request
    M-->>C: Mocked JSON Response
    T->>H: contains(".selector").click()
    H->>C: Trigger Event
    T->>H: expect(DOM).toHaveText()
```

This sequence illustrates how Hoot coordinates component rendering with mocked network requests.
Sources: [addons/api_doc/static/tests/api_doc.test.js:46-65](addons/api_doc/static/tests/api_doc.test.js#L46-L65)

## Continuous Integration and Review Process

The review process judges code against "House Rules" and functional merits. CI environments verify that new changes do not break existing modules.

### Review Steps
1. **Scope**: Reviewers work in a local checkout of the specific revision.
2. **Map**: Every changed file maps to a guideline section (e.g., Python files to "Naming").
3. **Rules Pass**: The code must meet structural requirements.
4. **Merits Pass**: Reviewers check edge cases, rounding, timezones, and concurrency.
5. **Report**: Deficiencies are logged with file paths and line numbers.

Sources: [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)

### Stable vs Master Policy
Tests in stable versions must remain minimal and match surrounding styles. In master, tests should apply all current guidelines and leverage new framework features.

Sources: [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)

## Summary

The Odoo testing framework integrates Python backend assertions with JavaScript Hoot component tests. Developers must provide tests for bug fixes and new features. CI processes enforce these requirements by executing suites across different module dependencies and browser configurations.

Sources: [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md), [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
