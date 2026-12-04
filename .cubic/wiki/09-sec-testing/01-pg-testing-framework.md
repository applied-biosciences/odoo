---
title: "Testing Framework & CI"
wiki_page_id: "pg-testing-framework"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
- [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md)
- [addons/website/static/tests/interactions/snippets/faq_horizontal.test.js](addons/website/static/tests/interactions/snippets/faq_horizontal.test.js)
- [addons/api_doc/static/tests/api_doc.test.js](addons/api_doc/static/tests/api_doc.test.js)
- [addons/api_doc/tests/test_doc.py](addons/api_doc/tests/test_doc.py)
- [odoo/addons/base/tests/test_ir_actions_report.py](odoo/addons/base/tests/test_ir_actions_report.py)
</details>

# Testing Framework & CI

The Odoo testing framework provides a suite of tools for validating both backend Python logic and frontend JavaScript interactions. This system ensures module stability through automated checks, performance benchmarks, and regression testing across different versions.

## Backend Python Testing

Backend tests validate server-side logic, ORM operations, and HTTP controllers. These tests primarily reside in the `tests/` directory of an addon.

### Test Case Types
Odoo utilizes specialized classes to handle different testing scenarios:

*  **TransactionCase:** You use this for tests that require a database transaction. Every test method runs in its own transaction and rolls back upon completion.
*  **HttpCase:** You use this for tests involving HTTP requests, controller routing, or tours. It allows you to simulate browser interactions and authenticate users.
*  **HttpCaseWithUserDemo:** A specialized case that provides a pre-authenticated demo user environment.

Sources: [odoo/addons/base/tests/test_ir_actions_report.py:32](odoo/addons/base/tests/test_ir_actions_report.py#L32), [addons/api_doc/tests/test_doc.py:22](addons/api_doc/tests/test_doc.py#L22)

### Test Tagging and Execution
You control test execution using the `@tagged` decorator. This allows for filtering tests during CI runs.

*  **post_install:** Runs the test after the module and its dependencies are installed.
*  **at_install:** Runs the test immediately after the module is installed.
*  **-standard:** Excludes the test from the standard test suite (used for specialized or heavy tests).

Sources: [addons/api_doc/tests/test_doc.py:21](addons/api_doc/tests/test_doc.py#L21), [odoo/addons/base/tests/test_ir_actions_report.py:32](odoo/addons/base/tests/test_ir_actions_report.py#L32)

```mermaid
flowchart TD
    A[Start Test Run] --> B{Check Tags}
    B -- at_install --> C[Run during module install]
    B -- post_install --> D[Run after all installs]
    C --> E[Rollback Transaction]
    D --> E
    E --> F[Report Success/Failure]
```

The diagram shows the lifecycle of a backend test execution based on tags and transaction handling. Sources: [odoo/addons/base/tests/test_ir_actions_report.py](odoo/addons/base/tests/test_ir_actions_report.py)

## Frontend JavaScript Testing (Hoot)

Frontend tests validate UI components, Owl templates, and browser interactions. These tests utilize the "hoot" framework and reside in `static/tests/`.

### Interaction and DOM Testing
Hoot provides utilities to simulate user events like scrolling, clicking, and keyboard input.

*  **startInteractions:** Initializes the UI components for testing.
*  **queryOne / queryFirst:** Selects elements from the virtual DOM.
*  **onRpc:** Mocks server responses for specific routes to isolate frontend logic.
*  **mountWithCleanup:** Renders a component and ensures it is destroyed after the test.

Sources: [addons/website/static/tests/interactions/snippets/faq_horizontal.test.js:1](addons/website/static/tests/interactions/snippets/faq_horizontal.test.js#L1), [addons/api_doc/static/tests/api_doc.test.js:15-30](addons/api_doc/static/tests/api_doc.test.js#L15-L30)

### Screen Size and Responsive Testing
You can simulate different devices by resizing the viewport within the test suite. This ensures UI responsiveness for small, medium, and large screens.

Sources: [addons/api_doc/static/tests/api_doc.test.js:46-51](addons/api_doc/static/tests/api_doc.test.js#L46-L51)

| Function | Purpose |
| :--- | :--- |
| `resize({ width })` | Changes the viewport size for responsive checks |
| `animationFrame()` | Waits for the browser to complete a render cycle |
| `expect(...).toHaveClass(...)` | Asserts UI state based on CSS classes |

Sources: [addons/api_doc/static/tests/api_doc.test.js:160-170](addons/api_doc/static/tests/api_doc.test.js#L160-L170)

## Continuous Integration (CI) and Development Workflow

Odoo enforces strict conventions for code submission to ensure CI stability and maintainability.

### Commit and Pull Request Standards
The CI system relies on commit headers to categorize changes. Every bug fix must include a test that reproduces the reported issue whenever possible.

*  **[FIX]:** Used for bug fixes. These often require reference trailers like `task-123` or `runbot-123`.
*  **[PERF]:** Used for performance improvements. These must include benchmarks in the commit message.
*  **runbot:** The automated CI tool that executes tests on every push.

Sources: [skills/odoo-git/SKILL.md:25-50](skills/odoo-git/SKILL.md#L25-L50), [skills/odoo-git/SKILL.md:120-130](skills/odoo-git/SKILL.md#L120-L130)

### Review Process
Code reviews are conducted in two passes:
1.  **Rules Pass:** Checks code against module structure, naming, and security guidelines.
2.  **Merits Pass:** Evaluates if tests would fail without the change and assesses performance at scale.

Sources: [skills/odoo-review/SKILL.md:20-40](skills/odoo-review/SKILL.md#L20-L40)

```mermaid
sequenceDiagram
    participant Developer
    participant Git
    participant Runbot
    participant Reviewer

    Developer->>Git: Push Commit [FIX]
    Git->>Runbot: Trigger CI Suite
    Runbot-->>Git: Tests Passed
    Git->>Reviewer: Request PR Review
    Reviewer->>Developer: Merits Pass (Check Tests)
    Developer->>Git: Rebase & Squash
```

The sequence diagram illustrates the integration between developer actions and the automated CI system. Sources: [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md), [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md)

## Stability and Versioning Policies

Testing requirements vary depending on the target branch:
*  **Master:** Guidelines apply to all new code.
*  **Stable Versions:** Focus is on minimal diffs and regression testing. Signature changes are avoided to prevent breaking existing extensions.

Sources: [skills/odoo-review/SKILL.md:65-75](skills/odoo-review/SKILL.md#L65-L75), [skills/odoo-guidelines/SKILL.md:24-30](skills/odoo-guidelines/SKILL.md#L24-L30)

Odoo's testing framework combines rigid commit standards with flexible backend and frontend tools to maintain a robust and scalable ERP ecosystem. This integration ensures that every contribution is verified by automated CI before merging into the core codebase.
