---
title: "Marketing and Mass Mailing"
wiki_page_id: "page-app-marketing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/mass_mailing/models/mailing.py](addons/mass_mailing/models/mailing.py)
- [addons/mass_mailing/__manifest__.py](addons/mass_mailing/__manifest__.py)
- [addons/mass_mailing/README.md](addons/mass_mailing/README.md)
- [addons/mass_mailing/demo/mailing_mailing.xml](addons/mass_mailing/demo/mailing_mailing.xml)
- [addons/mass_mailing/static/src/snippets/snippet_categories.xml](addons/mass_mailing/static/src/snippets/snippet_categories.xml)
</details>

# Marketing and Mass Mailing

Marketing and Mass Mailing provides tools to design, send, and track email campaigns. The system manages large-scale communication with leads, opportunities, and customers while providing real-time performance metrics.
Sources: [addons/mass_mailing/README.md:3-8](addons/mass_mailing/README.md#L3-L8)

The system integrates with other Odoo applications like CRM and Recruitment. It allows users to automate job offer answers or send templates from CRM opportunities based on marketing segments.
Sources: [addons/mass_mailing/README.md:21-25](addons/mass_mailing/README.md#L21-L25)

## Core Architecture and Data Model

The central component is the `mailing.mailing` model. It inherits from `mail.thread`, `mail.activity.mixin`, and `mail.render.mixin` to provide messaging and rendering capabilities.
Sources: [addons/mass_mailing/models/mailing.py:46-51](addons/mass_mailing/models/mailing.py#L46-L51)

### Mailing States

A mailing record moves through a specific lifecycle defined by the `state` field.

| State | Description |
| :--- | :--- |
| **Draft** | The initial creation stage where content is designed. |
| **In Queue** | The mailing is scheduled and waiting for the background cron job. |
| **Sending** | The system is actively processing recipients and generating emails. |
| **Sent** | All emails have been handed over to the mail server. |

Sources: [addons/mass_mailing/models/mailing.py:118-124](addons/mass_mailing/models/mailing.py#L118-L124)

The following diagram illustrates the state transitions of a mailing record:

```mermaid
graph TD
    A[Draft] -->|Schedule/Send| B[In Queue]
    B -->|Cron Trigger| C[Sending]
    C -->|Completion| D[Sent]
    B -.->|Cancel| A
    D -.->|Duplicate| A
```

This state machine ensures that high-volume mailings do not block the user interface by utilizing a queue system.
Sources: [addons/mass_mailing/models/mailing.py:440-452](addons/mass_mailing/models/mailing.py#L440-L452)

## Recipient Management

The system identifies recipients through the `mailing_model_id`. It supports various models such as `res.partner` (contacts) or `mailing.list` (dedicated mailing lists).
Sources: [addons/mass_mailing/models/mailing.py:141-155](addons/mass_mailing/models/mailing.py#L141-L155)

Dynamic domains allow users to filter specific segments of a database. The `mailing_domain` field stores the criteria used to search for recipient records.
Sources: [addons/mass_mailing/models/mailing.py:161-164](addons/mass_mailing/models/mailing.py#L161-L164)

### Exclusion and Blacklisting

The system protects against sending mail to blacklisted contacts via the `use_exclusion_list` field. This prevents unwanted communication and maintains sender reputation.
Sources: [addons/mass_mailing/models/mailing.py:173-176](addons/mass_mailing/models/mailing.py#L173-L176)

## A/B Testing Logic

A/B testing allows users to send different versions of a mailing to a percentage of the total audience. The system then selects a winner based on performance metrics like open rates or clicks.
Sources: [addons/mass_mailing/models/mailing.py:180-200](addons/mass_mailing/models/mailing.py#L180-L200)

```mermaid
flowchart TD
    Start[Total Audience] --> Split{A/B Testing Enabled?}
    Split -->|Yes| P1[Version A - 10%]
    Split -->|Yes| P2[Version B - 10%]
    Split -->|No| P3[Send to 100%]
    P1 --> Track[Track Performance]
    P2 --> Track
    Track --> Winner[Select Winner]
    Winner --> Final[Send Winner to remaining 80%]
```

The `ab_testing_pc` field defines the percentage of contacts used for the initial test.
Sources: [addons/mass_mailing/models/mailing.py:188-191](addons/mass_mailing/models/mailing.py#L188-L191)

## Content Design and Snippets

Mailing bodies are defined using HTML and XML templates. The `body_arch` field stores the structural design, while `body_html` contains the rendered content for email delivery.
Sources: [addons/mass_mailing/models/mailing.py:90-95](addons/mass_mailing/models/mailing.py#L90-L95)

The email designer organizes components into several snippet categories for easier construction:
- **Headers**: Logos and social media links.
- **Text**: Paragraphs, benefits, and call-to-action blocks.
- **Images**: Covers, masonry blocks, and image-text combinations.
- **People**: Team profiles, reviews, and testimonials.
- **Footers**: Links and contact information.

Sources: [addons/mass_mailing/static/src/snippets/snippet_categories.xml:6-15](addons/mass_mailing/static/src/snippets/snippet_categories.xml#L6-L15)

## Statistics and Performance Tracking

The system calculates engagement metrics through the `mailing.trace` model. It tracks whether emails were delivered, opened, clicked, or bounced.
Sources: [addons/mass_mailing/models/mailing.py:206-224](addons/mass_mailing/models/mailing.py#L206-L224)

### Key Statistics Fields

| Field | Purpose |
| :--- | :--- |
| `expected` | Total number of emails intended to be sent. |
| `sent` | Number of emails successfully handed to the server. |
| `opened_ratio` | Percentage of delivered emails that were opened. |
| `clicks_ratio` | Percentage of delivered emails that generated a click. |
| `bounced_ratio` | Percentage of emails that failed delivery due to invalid addresses. |

Sources: [addons/mass_mailing/models/mailing.py:210-230](addons/mass_mailing/models/mailing.py#L210-L230)

The `_compute_statistics` function aggregates data from `mailing.trace` records to update these values on the mailing record.
Sources: [addons/mass_mailing/models/mailing.py:348-385](addons/mass_mailing/models/mailing.py#L348-L385)

## Link Tracking System

The `link_tracker` integration allows the system to identify which recipients clicked on specific URLs.

```mermaid
sequenceDiagram
    participant User as Recipient
    participant LT as Link Tracker
    participant App as Mass Mailing App
    App->>User: Sends Email with Tracked Link
    User->>LT: Clicks URL
    LT->>LT: Logs Click & Timestamp
    LT->>App: Updates Mailing Click Statistics
```

The `convert_links` function replaces standard URLs with shortened, tracked versions before sending.
Sources: [addons/mass_mailing/models/mailing.py:808-825](addons/mass_mailing/models/mailing.py#L808-L825)

## Sending Process and Queueing

High-volume mailings use the `_process_mass_mailing_queue` cron job. This method searches for mailings in the `in_queue` or `sending` state where the scheduled date has passed.
Sources: [addons/mass_mailing/models/mailing.py:827-835](addons/mass_mailing/models/mailing.py#L827-L835)

```python
    @api.model
    def _process_mass_mailing_queue(self):
        mass_mailings = self.search([
            ('state', 'in', ('in_queue', 'sending')), 
            '|', ('schedule_date', '<', fields.Datetime.now()), 
            ('schedule_date', '=', False)
        ])
        for mass_mailing in mass_mailings:
            if len(mass_mailing._get_remaining_recipients()) > 0:
                mass_mailing.state = 'sending'
                mass_mailing._action_send_mail()
```

Sources: [addons/mass_mailing/models/mailing.py:827-841](addons/mass_mailing/models/mailing.py#L827-L841)

The `action_put_in_queue` method sets the state to `in_queue` and triggers the cron job for immediate or future execution.
Sources: [addons/mass_mailing/models/mailing.py:596-601](addons/mass_mailing/models/mailing.py#L596-L601)

## Conclusion

The Marketing and Mass Mailing system provides a scalable infrastructure for managing digital communications. By utilizing a background queue system, robust A/B testing, and comprehensive link tracking, it allows for data-driven campaign management while maintaining high delivery standards and database hygiene.
