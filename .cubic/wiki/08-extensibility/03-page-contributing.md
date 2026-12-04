---
title: "Contribution Guidelines & CLA"
wiki_page_id: "page-contributing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [doc/cla/sign-cla.md](doc/cla/sign-cla.md)
- [doc/cla/icla-1.0.md](doc/cla/icla-1.0.md)
- [doc/cla/ccla-1.0.md](doc/cla/ccla-1.0.md)
- [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md)
- [skills/odoo-review/SKILL.md](skills/odoo-review/SKILL.md)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
</details>

# Contribution Guidelines & CLA

The Odoo contribution guidelines define the legal and technical requirements for submitting code to the Odoo ecosystem. Contributors must sign a Contributor License Agreement (CLA) to protect the project's intellectual property and ensure the right to distribute contributions. The project follows strict Git conventions and house rules for addon development to maintain code quality across stable and master branches.

## Contributor License Agreement (CLA)

You must sign the Odoo CLA before Odoo S.A. accepts your pull request. The CLA defines the terms for granting intellectual property licenses for patches and code submissions. It protects the project from legal disputes regarding code ownership and prevents contributors from withdrawing contributions later.

Sources: [doc/cla/sign-cla.md:3-37](doc/cla/sign-cla.md#L3-L37), [doc/cla/icla-1.0.md:8-12](doc/cla/icla-1.0.md#L8-L12)

### CLA Submission Process

The project provides two primary ways to sign the CLA depending on whether you contribute as an individual or on behalf of a company.

#### Individual Contributors (ICLA)
If you are an individual making contributions on your own behalf, you must follow these steps:
1. Read the [Individual Contributor License Agreement](doc/cla/icla-1.0.md).
2. Create or modify a Pull Request on `odoo/odoo`.
3. Add a new file `<lowercase-github-login>.md` under `doc/cla/individual/`.
4. Include the required legal declaration with your name, Git email, and GitHub login.

Sources: [doc/cla/sign-cla.md:9-25](doc/cla/sign-cla.md#L9-L25), [doc/cla/icla-1.0.md:76-83](doc/cla/icla-1.0.md#L76-L83)

#### Corporate Contributors (CCLA)
If your contributions are written as part of employment, your employer must sign the Corporate CLA.
1. Read the [Corporate Contributor License Agreement](doc/cla/ccla-1.0.md).
2. Add a file `<lowercase-company-name>.md` under `doc/cla/corporate/`.
3. Include the list of authorized contributors in the file.
4. Individuals covered by a CCLA should still sign the ICLA for contributions not belonging to the employer.

Sources: [doc/cla/sign-cla.md:32-61](doc/cla/sign-cla.md#L32-L61), [doc/cla/ccla-1.0.md:94-106](doc/cla/ccla-1.0.md#L94-L106)

### Legal Protections
The CLA is a pure license agreement, not a copyright assignment. You keep the full copyright for your contributions while providing an irrevocable, perpetual, worldwide, non-exclusive, and royalty-free license to Odoo S.A.

Sources: [doc/cla/sign-cla.md:76-80](doc/cla/sign-cla.md#L76-L80), [doc/cla/icla-1.0.md:32-34](doc/cla/icla-1.0.md#L32-L34)

## Git and Pull Request Conventions

Odoo enforces specific Git house rules for all repositories, including commit message formatting and branch management.

### Commit Message Structure
A valid commit message consists of a header, a body explaining the "why," and reference trailers.

```text
[TAG] scope: summary

Body explaining why the change is made.

task-123
opw-456
```

Sources: [skills/odoo-git/SKILL.md:15-32](skills/odoo-git/SKILL.md#L15-L32)

#### Commit Tags
The header must start with a specific tag to categorize the change:

| Tag | Usage |
| --- | --- |
| `[FIX]` | Bug fix in stable or master |
| `[IMP]` | Incremental improvement (default for master) |
| `[ADD]` | New module |
| `[REM]` | Removed resources or dead code |
| `[REF]` | Refactoring or heavily rewritten feature |
| `[PERF]` | Performance improvements (requires benchmarks) |
| `[CLA]` | Signing the contributor license agreement |

Sources: [skills/odoo-git/SKILL.md:46-61](skills/odoo-git/SKILL.md#L46-L61)

### Pull Request Workflow

This diagram illustrates the lifecycle of a contribution from branch creation to merging.

```mermaid
flowchart TD
    A[Start Contribution] --> B{Choose Target}
    B -->|Bug Fix| C[Oldest affected stable branch]
    B -->|New Feature| D[Master branch]
    C --> E[Create Branch: target-topic]
    D --> E
    E --> F[Sign CLA]
    F --> G[Rebase on Target]
    G --> H[Open PR against odoo]
    H --> I{Review Pass}
    I -->|Merits/Rules Check| J[Address Feedback]
    J --> G
    I -->|Approved| K[Merge via Bot]
    K -->|Stable Fix| L[Automatic Forward-port]
```

Sources: [skills/odoo-git/SKILL.md:104-131](skills/odoo-git/SKILL.md#L104-L131), [CONTRIBUTING.md:11-13](CONTRIBUTING.md#L11-L13)

## Technical Review Standards

Code reviews consist of two distinct passes: the **Rules Pass** (verifying against house rules) and the **Merits Pass** (judging technical logic and edge cases).

### Review Process Logic
1. **Scope:** Work in a local checkout; never read code from saved copies or external diffs.
2. **Map:** Map every changed file to relevant guideline sections (e.g., ORM, Web, Security).
3. **Rules Pass:** Judge the diff against specific domain guidelines (Python, JS, XML).
4. **Merits Pass:** Check for concurrency, scalability, and edge case failures.

Sources: [skills/odoo-review/SKILL.md:17-45](skills/odoo-review/SKILL.md#L17-L45)

### Domain-Specific Guidelines
Guidelines are grouped by domain. Reviewers must read sections matching the files modified.

| Domain | Application |
| --- | --- |
| **ORM** | Recordsets, domains, context, and computes. |
| **Python** | Imports, naming, and model layout. |
| **Web** | JavaScript, Owl templates, and SCSS in `static/src/`. |
| **Security** | Access rights, `ir.access.csv`, and `sudo()` usage. |

Sources: [skills/odoo-guidelines/SKILL.md:21-42](skills/odoo-guidelines/SKILL.md#L21-L42), [skills/odoo-web-guidelines/SKILL.md:19-25](skills/odoo-web-guidelines/SKILL.md#L19-L25)

## Stable vs Master Policy

Different rules apply depending on the target branch of the contribution.

- **Stable Branches:** Prioritize minimal diffs and match surrounding code style. Signature changes are generally prohibited.
- **Master Branch:** Apply all current guidelines to new code. Perform large refactorings in separate `[MOV]` or `[REF]` commits.

Sources: [skills/odoo-review/SKILL.md:48-52](skills/odoo-review/SKILL.md#L48-L52), [CONTRIBUTING.md:14-15](CONTRIBUTING.md#L14-L15)

### Summary
The Odoo contribution process ensures legal clarity through the CLA and technical consistency through strict Git and coding guidelines. Success requires signing the agreement, following commit message formats, targeting the correct stable or master branch, and passing a two-stage code review.
