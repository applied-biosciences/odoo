---
title: "Code Quality & Linting"
wiki_page_id: "pg-code-quality"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [ruff.toml](ruff.toml)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
- [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md)
- [skills/odoo-guidelines/AUTHORING.md](skills/odoo-guidelines/AUTHORING.md)
- [skills/odoo-web-guidelines/AUTHORING.md](skills/odoo-web-guidelines/AUTHORING.md)
</details>

# Code Quality & Linting

Code Quality & Linting enforces house rules and technical standards across Odoo addons, framework code, and Git operations. The system combines automated static analysis through Ruff with a rigorous manual review process to ensure code remains maintainable, performant, and secure.

The project maintains distinct guidelines for different domains: backend Python/ORM code, frontend web framework code (JavaScript, Owl, SCSS), and Git commit hygiene.

## Automated Linting with Ruff

The project uses Ruff (version 0.16.1 or higher) for automated Python linting. Configuration resides in `ruff.toml` and targets Python 3.12.

### Configuration and Rules
Ruff selects specific rule categories to enforce coding standards. Key selected categories include:
*  **F (Pyflakes)** and **E/W (pycodestyle)**: Basic Python errors and style warnings.
*  **I (isort)**: Import sorting following Odoo documentation standards.
*  **BLE (blind-except)**: Prevents catching broad exceptions.
*  **PL (Pylint)**: Enforcement of Pylint conventions, errors, and warnings.
*  **RUF**: Ruff-specific rules for performance and correctness.

Sources: [ruff.toml:1-55](ruff.toml#L1-L55)

### Import Organization
Imports must follow a specific order defined in the configuration:
1. Future imports
2. Standard library
3. Third-party libraries
4. First-party (`odoo`)
5. Local folder (`odoo.addons`)

Sources: [ruff.toml:98-103](ruff.toml#L98-L103)

## Manual Review Process

The `odoo-review` skill defines a two-pass process for judging code changes. Reviewers use house rules as a baseline ("the floor") and then apply critical judgement ("merits pass").

```mermaid
flowchart TD
    Start[Check out Revision] --> Scope[Define Scope & Target Branch]
    Scope --> Map[Map Files to Guideline Sections]
    Map --> Read[Read Mapped Guidelines]
    Read --> RulesPass[Rules Pass: Check against House Rules]
    RulesPass --> MeritsPass[Merits Pass: Hunt for Logical Defects]
    MeritsPass --> Report[Generate Finding Report]
```

This diagram shows the standard lifecycle of a code review, emphasizing the transition from automated/rule-based checking to logical merit analysis. Sources: [skills/odoo-review/SKILL.md:21-50](skills/odoo-review/SKILL.md#L21-L50)

### Review Tiers
| Sibling Skill | Coverage Area |
| --- | --- |
| `odoo-guidelines` | Every file outside `static/` (Python, XML, manifest, tests). |
| `odoo-web-guidelines` | Files under `static/` (JS, Owl templates, SCSS, Hoot tests). |
| `odoo-security` | RPC methods, `sudo()` calls, raw SQL, `ir.access` rows. |

Sources: [skills/odoo-review/SKILL.md:14-19](skills/odoo-review/SKILL.md#L14-L19)

## Guideline Domains

### Backend Guidelines (odoo-guidelines)
Applies to Odoo addons (`addons/*`) for files outside the `static/` directory.

*  **ORM and Performance**: Requires batch ORM calls (no `create` in loops) and specific naming conventions for models and fields.
*  **XML and Views**: Dictates that view inheritance must anchor on names, never on position.
*  **Python/ORM**: Enforces specific patterns for computes, onchanges, constraints, and overrides.

Sources: [skills/odoo-guidelines/SKILL.md:1-48](skills/odoo-guidelines/SKILL.md#L1-L48)

### Web Guidelines (odoo-web-guidelines)
Applies to code in `static/src/` and `static/tests/`.

*  **File Organization**: Files must be organized by feature rather than by type (e.g., keeping components and styles together).
*  **JavaScript Patterns**: Developers must avoid getters for computations (use functions or `computed`) and avoid patching Odoo core code.
*  **Styling**: Enforces house rules for SCSS and CSS.

Sources: [skills/odoo-web-guidelines/SKILL.md:1-25](skills/odoo-web-guidelines/SKILL.md#L1-L25), [skills/odoo-web-guidelines/guidelines/javascript.md:1-22](skills/odoo-web-guidelines/guidelines/javascript.md#L1-L22)

## Git and Commit Hygiene

Linting extends to Git history through strict commit message formatting and branch management.

### Commit Message Structure
A valid commit message requires a specific header format: `[TAG] scope: summary`.

| Tag | Usage |
| --- | --- |
| `[FIX]` | Bug fix in stable or master. |
| `[IMP]` | Incremental improvement (default for master). |
| `[REF]` | Refactoring or heavy rewriting. |
| `[LINT]` | Lint pass or style cleanup. |
| `[PERF]` | Performance improvements (requires benchmarks). |

Sources: [skills/odoo-git/SKILL.md:46-68](skills/odoo-git/SKILL.md#L46-L68)

### Commit Validation Checklist
*  Header summary must complete the sentence "if applied, this commit will...".
*  Body must explain **why** the change was made, not just what changed.
*  Fixes must include steps to reproduce the bug.
*  Trailers must include `task-id` or `opw-id` references if they exist.

Sources: [skills/odoo-git/SKILL.md:10-128](skills/odoo-git/SKILL.md#L10-L128)

## Guideline Maintenance

The system allows for adding new guidelines, which are categorized as either **Conventions** (simple one-line rules) or **Rules** (complex requirements needing explanation).

```mermaid
classDiagram
    class Guideline {
        +String title
        +String domain
        +register()
    }
    class Convention {
        +String bulletPoint
    }
    class Rule {
        +String explanation
        +String alternative
        +String exceptions
    }
    Guideline <|-- Convention
    Guideline <|-- Rule
```

This diagram illustrates the relationship between the two types of standards maintained in the guidelines. Sources: [skills/odoo-guidelines/AUTHORING.md:13-35](skills/odoo-guidelines/AUTHORING.md#L13-L35)

## Conclusion
Code Quality & Linting in this project serves as a comprehensive framework for maintaining high technical standards. By combining automated checks via Ruff with specific domain guidelines and a structured human review process, the system ensures consistency, security, and performance across the Odoo ecosystem.
