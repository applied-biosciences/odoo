---
title: "Code Quality & Linting"
wiki_page_id: "page-linting"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [ruff.toml](ruff.toml)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
- [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md)
- [skills/odoo-web-guidelines/guidelines/javascript.md](skills/odoo-web-guidelines/guidelines/javascript.md)
- [skills/odoo-guidelines/AUTHORING.md](skills/odoo-guidelines/AUTHORING.md)
</details>

# Code Quality & Linting

Code Quality & Linting enforces house rules and technical standards across Odoo addon development. It ensures consistency in Python/ORM logic, JavaScript web framework code, and Git version control practices. The system combines automated checks, such as Ruff for Python, with a structured manual review process to maintain long-term stability and readability.

The project categorizes these standards into specialized domains. General addon rules for files outside the `static/` directory are managed via the `odoo-guidelines` skill, while web framework code (JavaScript, Owl templates, and SCSS) follows the `odoo-web-guidelines`.

Sources: [skills/odoo-guidelines/SKILL.md:1-20](skills/odoo-guidelines/SKILL.md#L1-L20), [skills/odoo-web-guidelines/SKILL.md:1-15](skills/odoo-web-guidelines/SKILL.md#L1-L15)

## Python Linting and Static Analysis

The project utilizes `ruff` (version 0.16.1 or higher) for automated Python linting. It targets Python 3.12 and enforces rules spanning syntax errors, code complexity, and organizational patterns.

### Linting Configuration
Automated checks are governed by `ruff.toml`. The configuration selects specific rule sets while ignoring others to accommodate project-specific patterns, such as complex structures or specific formatting requirements in test files.

| Rule Category | Description | Source ID |
| --- | --- | --- |
| flake8-blind-except | Prevents generic `except:` blocks | BLE |
| flake8-comprehensions | Optimizes collection literals | C |
| Pyflakes | Detects logical errors and unused imports | F |
| isort | Enforces import ordering | I |
| Pylint | Maps to standard Pylint conventions/errors | PL |
| Ruff-specific | Custom rules tailored for the Ruff tool | RUF |

Sources: [ruff.toml:9-70](ruff.toml#L9-L70)

### Import Organization
Python imports follow a strict hierarchy. The `isort` configuration defines the following order:
1. Future imports
2. Standard library
3. Third-party libraries
4. First-party (`odoo`)
5. Local folder (`odoo.addons`)

Sources: [ruff.toml:104-107](ruff.toml#L104-L107)

## JavaScript and Web Guidelines

Web-specific code located in `static/src/` and `static/tests/` follows distinct quality rules. These rules prioritize feature-based organization and discourage patterns that obscure execution flow.

### Core Web Principles
*  **Feature-based Organization:** Developers must group files by feature rather than type. A single folder contains the component, plugin, template, and styles for a specific feature.
*  **Avoid Getters:** Plain functions are preferred over getters. This makes execution explicit at call sites and allows for future arguments.
*  **Discourage Patching:** The `patch()` function is discouraged for core Odoo code. It complicates reasoning and maintenance; extension points are the preferred alternative.

Sources: [skills/odoo-web-guidelines/guidelines/javascript.md:1-25](skills/odoo-web-guidelines/guidelines/javascript.md#L1-L25)

```mermaid
flowchart TD
    subgraph FeatureFolder[Feature: Notification]
        A[notification.js]
        B[notification_plugin.js]
        C[notification.xml]
        D[notification.scss]
    end
    
    style FeatureFolder fill:#f9f,stroke:#333,stroke-width:2px
```

*The diagram shows the required file structure where all assets for a single feature are co-located, as mandated by the "Organize files by feature" rule.*
Sources: [skills/odoo-web-guidelines/guidelines/javascript.md:1-6](skills/odoo-web-guidelines/guidelines/javascript.md#L1-L6)

## Manual Review Process

The `odoo-review` skill defines a two-pass process for every code change. This ensures that even if automated linters pass, the logic meets project standards.

### Review Workflow
1.  **Scope:** Reviewers work in a local checkout of the specific revision. They check both community and enterprise halves of a change simultaneously.
2.  **Map:** Every changed file is mapped to relevant guideline sections (e.g., Python always maps to Imports and Naming).
3.  **Rules Pass:** The diff is judged against specific house rules.
4.  **Merits Pass:** The change is evaluated for logic errors, edge cases, performance at scale, and concurrency.

Sources: [skills/odoo-review/SKILL.md:21-50](skills/odoo-review/SKILL.md#L21-L50)

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Lint as Automated Lint (Ruff)
    participant Rev as Reviewer
    
    Dev->>Lint: Push Code
    Lint-->>Dev: Check Syntax & Imports
    Note over Dev, Lint: Ruff validates py312 standards
    Dev->>Rev: Open PR
    Rev->>Rev: Rules Pass (House Guidelines)
    Rev->>Rev: Merits Pass (Logic & Scale)
    Rev-->>Dev: Feedback / Approval
```

*The sequence illustrates the interaction between automated linting and the manual two-pass review process.*
Sources: [ruff.toml:9](ruff.toml#L9), [skills/odoo-review/SKILL.md:21-50](skills/odoo-review/SKILL.md#L21-L50)

## Commit and Git Standards

Code quality extends to version control history. The `odoo-git` skill enforces specific commit tags and message structures to ensure the "why" of a change is documented.

### Commit Tagging System
Every commit header must start with a tag identifying the nature of the change.

| Tag | Usage |
| --- | --- |
| `[FIX]` | Bug fix in stable or master branches |
| `[IMP]` | Incremental improvement (default for master) |
| `[LINT]` | Dedicated pass for linting fixes |
| `[PERF]` | Changes specifically targeting speed or memory |
| `[REF]` | Refactoring or heavy rewrites |
| `[MOV]` | Moving files without content changes |

Sources: [skills/odoo-git/SKILL.md:44-60](skills/odoo-git/SKILL.md#L44-L60)

### Message Formatting
Commit messages require a header (max 70-80 characters), a body explaining the "why", and reference trailers (e.g., `task-123`). The body must use plain ASCII punctuation to ensure searchability.
Sources: [skills/odoo-git/SKILL.md:11-40](skills/odoo-git/SKILL.md#L11-L40), [skills/odoo-git/SKILL.md:79-84](skills/odoo-git/SKILL.md#L79-L84)

## Guideline Authoring

Guidelines themselves must follow a specific quality standard to be actionable for reviewers.

*  **Conventions:** One-line choices (e.g., 4-space indent) requiring no explanation.
*  **Rules:** Sections that provide a clear "yes/no" check for reviewers, followed by the rationale and exceptions.
*  **Examples:** Schematic and minimal snippets. Guidelines must use generic names like `library.book` rather than real project models to avoid polluting global search results.

Sources: [skills/odoo-guidelines/AUTHORING.md:10-40](skills/odoo-guidelines/AUTHORING.md#L10-L40), [skills/odoo-web-guidelines/AUTHORING.md:10-30](skills/odoo-web-guidelines/AUTHORING.md#L10-L30)

Maintenance of code quality is a continuous effort involving both automated tools like Ruff and a rigorous, structured peer-review process designed to find defects that static analysis cannot detect.
