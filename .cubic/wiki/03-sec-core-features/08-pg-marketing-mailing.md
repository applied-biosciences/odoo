---
title: "Marketing and Mass Mailing"
wiki_page_id: "pg-marketing-mailing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/mass_mailing/models/mailing.py](addons/mass_mailing/models/mailing.py)
- [addons/mass_mailing/__manifest__.py](addons/mass_mailing/__manifest__.py)
- [addons/mass_mailing/README.md](addons/mass_mailing/README.md)
- [addons/mass_mailing/demo/mailing_mailing.xml](addons/mass_mailing/demo/mailing_mailing.xml)
- [addons/mass_mailing/static/src/snippets/snippet_categories.xml](addons/mass_mailing/static/src/snippets/snippet_categories.xml)
- [addons/mass_mailing_themes/views/mass_mailing_themes_templates.xml](addons/mass_mailing_themes/views/mass_mailing_themes_templates.xml)
</details>

# Marketing and Mass Mailing

The Mass Mailing system facilitates the design, sending, and tracking of email marketing campaigns to targeted recipient lists. It integrates with various Odoo models to allow communication with leads, opportunities, or customers, providing real-time statistics on campaign performance such as delivery, open, and reply rates.

Sources: [addons/mass_mailing/__manifest__.py:5](addons/mass_mailing/__manifest__.py#L5), [addons/mass_mailing/README.md:1-10](addons/mass_mailing/README.md#L1-L10)

## Core Architecture and Models

The system centers on the `mailing.mailing` model, which defines the content, recipients, and scheduling logic for email campaigns.

### Key Data Structures

The `mailing.mailing` model inherits from core Odoo mixins to support threaded discussions and advanced rendering:
- `mail.thread`: Manages communication history and the chatter.
- `mail.activity.mixin`: Handles scheduled activities related to the mailing.
- `mail.render.mixin`: Provides QWeb and inline template rendering engines for email bodies.

Sources: [addons/mass_mailing/models/mailing.py:46-51](addons/mass_mailing/models/mailing.py#L46-L51)

### Mailing States
Mailings follow a linear state machine represented by the `state` field:

| State | Description |
| --- | --- |
| `draft` | Initial state where content and recipients are defined. |
| `in_queue` | Scheduled for sending; waiting for the cron job to process. |
| `sending` | Currently processing recipients and creating mail records. |
| `done` | Sending process is complete. |

Sources: [addons/mass_mailing/models/mailing.py:108-114](addons/mass_mailing/models/mailing.py#L108-L114)

## Email Design and Content

The system utilizes a snippet-based editor to construct email bodies. Content is stored in `body_arch` (the architectural structure) and converted to `body_html` for final delivery.

### Visual Components
A dedicated snippet library provides pre-designed blocks organized by category:
- **Headers**: Logos, social media links, and navigation menus.
- **Images**: Covers, masonry blocks, and text-image combinations.
- **People**: Team profiles, testimonials, and author blocks.
- **Columns**: Multi-column layouts and feature showcases.
- **Footers**: Contact info, unsubscribe links, and legal notices.

Sources: [addons/mass_mailing/static/src/snippets/snippet_categories.xml:8-100](addons/mass_mailing/static/src/snippets/snippet_categories.xml#L8-L100)

### Image Processing
The system automatically converts inline base64 images into `ir.attachment` records during creation or modification of the mailing body. This ensures emails remain lightweight and images are served via accessible URLs.

Sources: [addons/mass_mailing/models/mailing.py:539-600](addons/mass_mailing/models/mailing.py#L539-L600)

## Recipient Targeting and Filtering

The system determines recipients based on selected models and dynamic domains.

### Recipient Models
Users can target any model where mailing is enabled, such as `res.partner`, `mailing.list`, or `mailing.contact`. If a `mailing.list` is chosen, the system targets the associated `mailing.contact` records.

Sources: [addons/mass_mailing/models/mailing.py:127-142](addons/mass_mailing/models/mailing.py#L127-L142)

### Workflow of Recipient Selection

```mermaid
flowchart TD
    A[Start Mailing] --> B{Mailing Model?}
    B -->|Mailing List| C[Select Contact Lists]
    B -->|Other Model| D[Define Domain Filter]
    C --> E[Fetch Mailing Contacts]
    D --> F[Search Records by Domain]
    E --> G[Exclude Canceled/Opted-out]
    F --> G
    G --> H[Final Recipient IDs]
```

The system filters out duplicates and blacklisted emails through the `_get_seen_list` and `_get_opt_out_list` methods.

Sources: [addons/mass_mailing/models/mailing.py:440-520](addons/mass_mailing/models/mailing.py#L440-L520)

## A/B Testing Logic

A/B testing allows users to send different versions of a mailing to a subset of recipients to test effectiveness.

### A/B Testing Configuration
- **Percentage (`ab_testing_pc`)**: Determines the portion of the total recipient list used for the test versions.
- **Winner Selection**: The winner is determined based on criteria such as `opened_ratio`, `replied_ratio`, `clicks_ratio`, or manual selection.
- **Siblings**: Different mailing records linked to the same `utm.campaign` act as test variants.

Sources: [addons/mass_mailing/models/mailing.py:165-188](addons/mass_mailing/models/mailing.py#L165-L188)

### A/B Test Execution

```mermaid
sequenceDiagram
    participant U as User
    participant M as mailing.mailing
    participant C as Cron Job
    U->>M: Enable A/B Testing
    U->>M: Set percentage (e.g. 10%)
    U->>M: Send variant
    M->>M: Calculate random subset
    M->>M: Send to subset
    Note over M: Wait for results...
    C->>M: action_send_winner_mailing()
    M->>M: Compare variant stats
    M->>M: Select winner
    M->>U: Send winner to remaining 90%
```

Sources: [addons/mass_mailing/models/mailing.py:380-420](addons/mass_mailing/models/mailing.py#L380-L420)

## Sending and Queue Management

Mass mailings are processed asynchronously to handle large volumes without impacting system performance.

### The Mailing Queue
When a user clicks "Send", the mailing enters the `in_queue` state. A cron job (`ir_cron_mass_mailing_queue`) triggers the `_process_mass_mailing_queue` method, which:
1. Searches for mailings in `in_queue` or `sending` state.
2. Identifies remaining recipients for each mailing.
3. Batch-creates `mail.mail` records using the `mail.compose.message` wizard logic.
4. Updates the mailing state to `done` once all recipients are processed.

Sources: [addons/mass_mailing/models/mailing.py:317-323](addons/mass_mailing/models/mailing.py#L317-L323), [addons/mass_mailing/models/mailing.py:615-640](addons/mass_mailing/models/mailing.py#L615-L640)

## Statistics and KPI Tracking

The system tracks engagement metrics for every mailing through the `mailing.trace` model.

### Key Performance Indicators (KPIs)
The `_compute_statistics` method calculates the following:
- **Received Ratio**: Percentage of delivered emails relative to expected.
- **Opened Ratio**: Percentage of opened emails relative to those delivered without error.
- **Replied Ratio**: Percentage of replies relative to those delivered without error.
- **Bounced Ratio**: Percentage of emails that bounced.

Sources: [addons/mass_mailing/models/mailing.py:190-213](addons/mass_mailing/models/mailing.py#L190-L213), [addons/mass_mailing/models/mailing.py:240-280](addons/mass_mailing/models/mailing.py#L240-L280)

### KPI Reports
If the `mass_mailing.mass_mailing_reports` parameter is enabled, the system automatically sends a summary email to the mailing's responsible user 24 hours after completion.

Sources: [addons/mass_mailing/models/mailing.py:642-652](addons/mass_mailing/models/mailing.py#L642-L652), [addons/mass_mailing/models/mailing.py:656-708](addons/mass_mailing/models/mailing.py#L656-L708)

## Summary

The Marketing and Mass Mailing module provides a robust framework for high-volume email communication. By leveraging snippet-based design, automated image handling, and asynchronous queue processing, it ensures professional delivery. Integrated A/B testing and comprehensive KPI tracking allow for data-driven campaign optimization within the Odoo ecosystem.
