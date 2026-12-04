---
title: "Contribution Guidelines"
wiki_page_id: "pg-contribution-guidelines"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [doc/cla/sign-cla.md](doc/cla/sign-cla.md)
- [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
- [skills/odoo-guidelines/AUTHORING.md](skills/odoo-guidelines/AUTHORING.md)
- [doc/cla/icla-1.0.md](doc/cla/icla-1.0.md)
- [doc/cla/ccla-1.0.md](doc/cla/ccla-1.0.md)
</details>

# Contribution Guidelines

Contribution guidelines define the standards for participating in the Odoo project. They ensure code quality, consistency, and legal compliance across community, enterprise, and custom addons. These guidelines cover legal agreements, versioning policies, Git conventions, and technical house rules for both Python and JavaScript code.

The project prioritizes Pull Requests (PRs) over issue reports. You must make PRs against the correct version and adhere to stable series restrictions where applicable.
Sources: [CONTRIBUTING.md:1-12](CONTRIBUTING.md#L1-L12), [skills/odoo-git/SKILL.md:10-15](skills/odoo-git/SKILL.md#L10-L15)

## Legal Requirements: Contributor License Agreement (CLA)

You must sign the Odoo Contributor License Agreement (CLA) before the project leads can accept your contributions. The CLA clarifies intellectual property licenses and protects the project, its users, and contributors from legal disputes.

### Individual vs Corporate CLA
*  **Individual (ICLA):** Required for individual contributors making contributions on their own behalf.
*  **Corporate (CCLA):** Required if contributions are made as part of employment. The employer must sign the CCLA and list authorized employees in Schedule A.
Sources: [doc/cla/icla-1.0.md:1-15](doc/cla/icla-1.0.md#L1-L15), [doc/cla/ccla-1.0.md:1-20](doc/cla/ccla-1.0.md#L1-L20)

### Signature Procedure
1.  Read the relevant agreement ([ICLA](doc/cla/icla-1.0.md) or [CCLA](doc/cla/ccla-1.0.md)).
2.  Add a new Markdown file under `doc/cla/individual/` or `doc/cla/corporate/`.
3.  Name the file using your lowercase GitHub login or company name.
4.  Submit a Pull Request with this file containing the required legal declaration and signature details.
Sources: [doc/cla/sign-cla.md:9-45](doc/cla/sign-cla.md#L9-L45)

## Git Conventions and Workflow

Odoo enforces specific house rules for Git usage to maintain a clean and searchable history.

### Commit Message Format
A commit message consists of a header, a why-first body, and reference trailers.

*  **Header:** `[TAG] scope: summary`. The summary must be an imperative verb, about 50 characters, and should not end with a period.
*  **Body:** Describes the purpose and "why" of the change. For bug fixes, it must include reproduction steps.
*  **Trailers:** Include references like `task-123`, `opw-5678`, or `Fixes #123`.

#### Header Tags
| Tag | Use |
| --- | --- |
| `[FIX]` | Bug fix in stable or master |
| `[IMP]` | Incremental improvement (default for master) |
| `[REF]` | Refactoring |
| `[ADD]` | New module |
| `[MOV]` | Files moved without content change |
| `[PERF]` | Performance improvements (requires benchmark data) |
Sources: [skills/odoo-git/SKILL.md:17-80](skills/odoo-git/SKILL.md#L17-L80)

### Branching and Pull Request Hygiene
*  **Targeting:** Fixes for stable versions target the oldest affected supported branch. New features target `master`.
*  **Rebasing:** Always rebase your branch on the target branch before submitting. Never merge the target branch into your feature branch.
*  **Commits:** Use one logical change per commit and one module per commit.
*  **Naming:** Use `<target>-<topic>` (e.g., `17.0-fix-order-search`).
Sources: [skills/odoo-git/SKILL.md:111-140](skills/odoo-git/SKILL.md#L111-L140)

## Technical House Rules (Odoo Skills)

Technical guidelines are split into domain-specific "skills" that developers must read based on the files they modify.

### Code Organization
*  **Addon Code:** Rules for Python, XML, and ORM usage are in `odoo-guidelines`.
*  **Web Framework:** Rules for JavaScript, Owl templates, and SCSS under `static/` are in `odoo-web-guidelines`.
*  **Security:** Covers controllers, `sudo()` calls, raw SQL, and access rights.
Sources: [skills/odoo-guidelines/SKILL.md:1-10](skills/odoo-guidelines/SKILL.md#L1-L10), [skills/odoo-web-guidelines/SKILL.md:1-10](skills/odoo-web-guidelines/SKILL.md#L1-L10)

### Development Flow Diagram
The following diagram illustrates the standard flow for a contribution from inception to review.

```mermaid
flowchart TD
    A[Identify Need/Bug] --> B{Signed CLA?}
    B -- No --> C[Submit CLA PR]
    B -- Yes --> D[Create Branch from Target]
    C --> D
    D --> E[Apply House Rules]
    E --> F[Write Tests]
    F --> G[Commit with TAG]
    G --> H[Open PR against odoo/odoo]
    H --> I[Review Process]
    I --> J{Approved?}
    J -- No --> K[Rebase and Fixup]
    K --> I
    J -- Yes --> L[Merged]
```

This diagram represents the procedural requirements for code submission. 
Sources: [skills/odoo-git/SKILL.md:111-145](skills/odoo-git/SKILL.md#L111-L145), [doc/cla/sign-cla.md:9-45](doc/cla/sign-cla.md#L9-L45)

## Review Process

Every review involves two distinct passes to ensure the floor (rules) and ceiling (merits) are met.

1.  **Scope Pass:** Reviewers check out the code locally, including sibling repositories (e.g., enterprise), and map changed files to guideline sections.
2.  **Rules Pass:** The diff is judged against specific house rules (e.g., "no create call inside a loop").
3.  **Merits Pass:** Reviewers hunt for edge cases, performance bottlenecks at scale, and verify that tests fail without the change.
4.  **Reporting:** Findings must include the file/line, the defect, a concrete failure scenario, and the relevant guideline section.
Sources: [skills/odoo-review/SKILL.md:15-55](skills/odoo-review/SKILL.md#L15-L55)

### Review Sequence
The sequence below shows how a reviewer interacts with a submission.

```mermaid
sequenceDiagram
    participant Author
    participant Reviewer
    participant Bot as Merge Bot
    Author->>Reviewer: Open PR [FIX] scope: ...
    Reviewer->>Reviewer: Local Checkout & Map Rules
    Reviewer->>Reviewer: Rules Pass (House Rules)
    Reviewer->>Reviewer: Merits Pass (Logic/Scale)
    Reviewer-->>Author: Request Changes (with Scenarios)
    Author->>Author: git commit --fixup
    Author->>Author: git push --force-with-lease
    Author-->>Reviewer: Updated
    Reviewer->>Bot: Approve
    Bot->>Bot: Forward-port to newer versions
```

This sequence shows the interaction between the contributor, reviewer, and automated tooling.
Sources: [skills/odoo-review/SKILL.md:15-55](skills/odoo-review/SKILL.md#L15-L55), [skills/odoo-git/SKILL.md:120-140](skills/odoo-git/SKILL.md#L120-L140)

## Writing New Guidelines
Guidelines are categorized as either **Conventions** or **Rules**.
*  **Conventions:** Single-line choices needing no explanation (e.g., `_id` suffix on `Many2one`).
*  **Rules:** Require explanation, a "why" section, and identified alternatives. They must be written such that a reviewer can answer "yes" or "no" to compliance.
Sources: [skills/odoo-guidelines/AUTHORING.md:10-35](skills/odoo-guidelines/AUTHORING.md#L10-L35)

## Summary
Contributors must strictly adhere to legal and technical standards to maintain the integrity of the Odoo ecosystem. The process emphasizes clear "why-first" communication in Git history, rigorous local testing, and a dual-pass review system. Signing a CLA is the prerequisite for any mergeable contribution.
Sources: [CONTRIBUTING.md:1-12](CONTRIBUTING.md#L1-L12), [skills/odoo-review/SKILL.md:58-65](skills/odoo-review/SKILL.md#L58-L65)
