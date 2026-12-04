---
title: "Mail and Messaging System"
wiki_page_id: "pg-mail-messaging"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/mail/models/mail_template.py](addons/mail/models/mail_template.py)
- [addons/mail/__manifest__.py](addons/mail/__manifest__.py)
- [addons/mail/data/mail_templates_chatter.xml](addons/mail/data/mail_templates_chatter.xml)
- [addons/mail/demo/discuss_channel_demo.xml](addons/mail/demo/discuss_channel_demo.xml)
- [addons/test_mail/models/test_mail_models.py](addons/test_mail/models/test_mail_models.py)
- [addons/mass_mailing/__manifest__.py](addons/mass_mailing/__manifest__.py)
- [addons/mass_mailing/demo/mailing_mailing.xml](addons/mass_mailing/demo/mailing_mailing.xml)
</details>

# Mail and Messaging System

The Mail and Messaging System manages internal and external communications. It provides tools for real-time chatting, private channels, a mail gateway for email integration, and a "Chatter" component for document-based conversations. The system integrates with standard email protocols (POP/IMAP) to automate document creation and updates from incoming messages.

Sources: [addons/mail/__manifest__.py:12-61](addons/mail/__manifest__.py#L12-L61)

## System Architecture

The messaging architecture relies on several core models and components that handle message creation, notification routing, and real-time delivery.

### Core Components

| Component | Description |
| --- | --- |
| **Discuss (Chat)** | Supports 1-to-1 or group communication including text, voice, and video calls. |
| **Mail Gateway** | Connects Odoo to external POP/IMAP servers to download and process emails. |
| **Chatter** | Attaches threads to specific records, allowing contextual updates and follower notifications. |
| **Mail Templates** | Defines reusable layouts and dynamic content for outgoing emails. |

Sources: [addons/mail/__manifest__.py:18-35](addons/mail/__manifest__.py#L18-L35), [addons/mail/models/mail_template.py:17-21](addons/mail/models/mail_template.py#L17-L21)

### Message Processing Flow

The system processes incoming mail to create or update records. When a user replies to an email sent from the system, the gateway collects the answer and attaches it to the original document.

```mermaid
flowchart TD
    A[Incoming Email] --> B{Mail Gateway}
    B --> C[Create New Document]
    B --> D[Attach to Existing Thread]
    D --> E[Notify Followers]
    C --> E
    E --> F[Bus Service Real-time Update]
```

The diagram shows how incoming emails are routed through the gateway to either spawn new documents or update existing conversation threads.
Sources: [addons/mail/__manifest__.py:47-59](addons/mail/__manifest__.py#L47-L59), [addons/mail/__manifest__.py:126-130](addons/mail/__manifest__.py#L126-L130)

## Mail Templates

The `mail.template` model generates dynamic email content. It inherits from `mail.render.mixin` to support QWeb and inline template rendering.

### Template Configuration
Templates use placeholders to inject record data into fields like `subject`, `email_to`, and `body_html`. Users can configure outgoing mail servers and scheduled sending dates.

Sources: [addons/mail/models/mail_template.py:46-95](addons/mail/models/mail_template.py#L46-L95)

### Rendering Logic
The system classifies records by language before rendering to ensure recipients receive content in their preferred language. It processes attachments, including dynamic reports generated from `ir.actions.report`.

```mermaid
sequenceDiagram
    participant App as "Application Logic"
    participant MT as "mail.template"
    participant RM as "mail.render.mixin"
    participant AR as "ir.actions.report"
    
    App->>MT: send_mail(res_id)
    MT->>MT: _classify_per_lang(res_ids)
    MT->>RM: _render_field(body_html)
    RM-->>MT: Rendered HTML
    MT->>AR: _render_qweb_pdf()
    AR-->>MT: PDF Attachment
    MT->>App: Created mail.mail record
```

This sequence represents the internal method calls triggered when a mail template is used to generate a message.
Sources: [addons/mail/models/mail_template.py:417-485](addons/mail/models/mail_template.py#L417-L485), [addons/mail/models/mail_template.py:584-620](addons/mail/models/mail_template.py#L584-L620)

## Discussion Channels

The `discuss.channel` model organizes communication into categories such as "Favorites," "Community," and "Admin." Channels can be public or private and support member management via `discuss.channel.member`.

### Channel Categories and Members
*  **Categories**: Used to group channels in the sidebar (e.g., Products & Services).
*  **Members**: Tracks participation, seen message status, and specific roles (e.g., owner).
*  **Sub-threads**: Channels can be spawned from specific notification messages to create focused discussions.

Sources: [addons/mail/demo/discuss_channel_demo.xml:5-135](addons/mail/demo/discuss_channel_demo.xml#L5-L135)

## Mail Threading and Notifications

Models inheriting from `mail.thread` gain the ability to maintain a communication log. The system uses subtypes to filter which events trigger notifications to followers.

### Threading Mixins
The system provides several mixins to extend messaging functionality:
*  **mail.thread**: Basic communication history.
*  **mail.thread.blacklist**: Adds email blacklisting support for mass mailing.
*  **mail.thread.main.attachment**: Manages primary attachments for the thread.
*  **mail.alias.mixin**: Links the record to a specific email alias for incoming mail.

Sources: [addons/test_mail/models/test_mail_models.py:4-106](addons/test_mail/models/test_mail_models.py#L4-L106)

### Notification Templates
Common system events use standard XML templates to notify users, such as when they are assigned to a document or an activity.

| Template ID | Event Trigger |
| --- | --- |
| `message_user_assigned` | User is assigned to a document (e.g., Task, Lead). |
| `message_activity_assigned` | A specific activity (e.g., Call, Email) is assigned. |
| `mail_tracking_template` | Field values change on a tracked record. |

Sources: [addons/mail/data/mail_templates_chatter.xml:5-88](addons/mail/data/mail_templates_chatter.xml#L5-L88)

## Email Marketing (Mass Mailing)

The Email Marketing module (`mass_mailing`) builds upon the core mail system to handle large-scale outbound communication. It introduces `mailing.mailing` for campaign management and `mailing.list` for recipient lists.

### Mailing Configuration
A `mailing.mailing` record defines the target model (e.g., `res.partner`), the domain for filtering recipients, and the campaign parameters. It supports link tracking to measure engagement.

Sources: [addons/mass_mailing/demo/mailing_mailing.xml:18-47](addons/mass_mailing/demo/mailing_mailing.xml#L18-L47)

### Asset Bundles
The system uses specialized asset bundles for rendering mail content in isolated environments:
*  `mass_mailing.assets_builder`: Tools for designing emails.
*  `mass_mailing.assets_iframe_style`: The CSS required to render email previews exactly as they will appear in mail clients.

Sources: [addons/mass_mailing/__manifest__.py:79-115](addons/mass_mailing/__manifest__.py#L79-L115)

## Summary

The Mail and Messaging System provides a unified framework for Odoo communications. By combining document-based "Chatter," real-time "Discuss" channels, and a robust "Mail Gateway," the system ensures that all business interactions are captured, tracked, and accessible within the relevant application context.
