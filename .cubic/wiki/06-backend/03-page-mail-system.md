---
title: "Mail and Messaging System"
wiki_page_id: "page-mail-system"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/mail/models/mail_template.py](addons/mail/models/mail_template.py)
- [addons/mail/__manifest__.py](addons/mail/__manifest__.py)
- [addons/mail/data/mail_templates_chatter.xml](addons/mail/data/mail_templates_chatter.xml)
- [addons/test_mail/models/test_mail_models.py](addons/test_mail/models/test_mail_models.py)
- [addons/mass_mailing/__manifest__.py](addons/mass_mailing/__manifest__.py)
- [addons/mail/demo/discuss_channel_demo.xml](addons/mail/demo/discuss_channel_demo.xml)
</details>

# Mail and Messaging System

The Mail and Messaging System provides a centralized framework for internal and external communication. It supports real-time chat, email gateway integration, document-based conversations (Chatter), and mass mailing campaigns. The system manages notifications, message threading, and automated mail delivery via POP/IMAP and SMTP protocols.

Sources: [addons/mail/__manifest__.py:12-42](addons/mail/__manifest__.py#L12-L42), [addons/mass_mailing/__manifest__.py:3-15](addons/mass_mailing/__manifest__.py#L3-L15)

## System Architecture

The messaging system relies on several core components to handle different types of communication. The `Discuss` module serves as the foundation, providing chat, voice/video calls, and channel management. The `Mail` module provides the underlying engine for email rendering, template management, and document threading.

### Core Components

| Component | Description |
| :--- | :--- |
| **Discuss** | Handles real-time one-to-one or group communication, including voice and video calls. |
| **Mail Gateway** | Manages incoming and outgoing emails, integrating Odoo documents with external email servers. |
| **Chatter** | Provides contextual conversation tools on specific documents, including follower management and activity logging. |
| **Templates** | Defines reusable layouts and dynamic content for emails and notifications. |

Sources: [addons/mail/__manifest__.py:12-65](addons/mail/__manifest__.py#L12-L65), [addons/mail/models/mail_template.py:15-20](addons/mail/models/mail_template.py#L15-L20)

### Message Flow Diagram

The following diagram illustrates how the system processes messages from creation to delivery.

```mermaid
flowchart TD
    User[User/System Action] --> Template[Mail Template Rendering]
    Template --> MailRecord[mail.mail Creation]
    MailRecord --> Queue[Mail Queue Manager]
    Queue --> Server[Outgoing Mail Server]
    Server --> Internet((External Recipient))
    
    Incoming((Incoming Email)) --> Gateway[Mail Gateway]
    Gateway --> Thread[mail.thread Integration]
    Thread --> Document[Target Document/Chatter]
```

Sources: [addons/mail/__manifest__.py:45-65](addons/mail/__manifest__.py#L45-L65), [addons/mail/models/mail_template.py:440-480](addons/mail/models/mail_template.py#L440-L480)

## Mail Templates and Rendering

The `mail.template` model defines templates for automated emails. It uses the `mail.render.mixin` to generate dynamic content based on document fields.

### Key Template Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `model_id` | Many2one | The document model this template applies to (e.g., `res.partner`). |
| `subject` | Char | The email subject, supporting dynamic placeholders. |
| `body_html` | Html | The main content rendered using the QWeb engine. |
| `email_from` | Char | The sender address or dynamic expression. |
| `auto_delete` | Boolean | If true, removes the mail record after successful sending. |

Sources: [addons/mail/models/mail_template.py:38-100](addons/mail/models/mail_template.py#L38-L100)

### Rendering Process

When sending a mail, the system performs a multi-step rendering process:
1. **Language Classification**: The system groups recipients by their preferred language to render localized content.
2. **Field Rendering**: It renders dynamic expressions for subject, body, and recipients.
3. **Attachment Generation**: It attaches static files or generates dynamic PDF reports.
4. **Encapsulation**: It wraps the body in a defined notification layout (e.g., `mail.mail_notification_layout`).

Sources: [addons/mail/models/mail_template.py:365-430](addons/mail/models/mail_template.py#L365-L430), [addons/mail/models/mail_template.py:535-560](addons/mail/models/mail_template.py#L535-L560)

## Discussion Channels and Groups

Real-time communication occurs within `discuss.channel`. Channels can be public, private, or linked to specific user groups.

```mermaid
classDiagram
    class DiscussChannel {
        +Char name
        +Text description
        +Selection channel_type
        +Many2one parent_channel_id
    }
    class DiscussChannelMember {
        +Many2one partner_id
        +Many2one channel_id
        +Selection channel_role
    }
    class MailMessage {
        +Text body
        +Selection message_type
        +Many2one author_id
        +Datetime date
    }
    DiscussChannel "1" -- "*" DiscussChannelMember : has members
    DiscussChannel "1" -- "*" MailMessage : contains messages
```

Sources: [addons/mail/demo/discuss_channel_demo.xml:5-180](addons/mail/demo/discuss_channel_demo.xml#L5-L180)

### Channel Types and Sub-threads
Channels support hierarchical structures. A channel can have a `parent_channel_id`, creating sub-threads for specific topics such as "Ideas & Suggestions" or "Troubleshooting" within a larger organizational channel.

Sources: [addons/mail/demo/discuss_channel_demo.xml:146-180](addons/mail/demo/discuss_channel_demo.xml#L146-L180)

## Chatter and Mail Threading

The `mail.thread` mixin enables messaging capabilities on any Odoo model. It tracks changes (auditing) and manages the follower list for a record.

### Mixin Implementation
Models inherit from `mail.thread` to gain chatter features. The system automatically creates a `mail.message` when users post comments or when tracked fields change.

```python
class MailTestSimple(models.Model):
    _name = "mail.test.simple"
    _inherit = ['mail.thread']

    name = fields.Char()
    email_from = fields.Char()
```

Sources: [addons/test_mail/models/test_mail_models.py:4-10](addons/test_mail/models/test_mail_models.py#L4-L10)

### Notification Templates
Odoo uses standard XML templates to format system-generated messages in the chatter, such as user assignments or activity deadlines.

```xml
<template id="message_user_assigned" technical_usage="mail_post_source">
    <span>Dear <t t-out="object.user_id.sudo().name"/>,</span>
    <br/><br/>
    <span>You have been assigned to the <t t-out="model_description or 'document'"/> <t t-out="object.display_name"/>.</span>
</template>
```

Sources: [addons/mail/data/mail_templates_chatter.xml:5-12](addons/mail/data/mail_templates_chatter.xml#L5-L12)

## Mail Gateway and Incoming Mail

The system retrieves incoming emails using POP3 or IMAP. It matches incoming messages to existing threads using the `Message-ID` or references in the email headers. If no match is found, the system can trigger "Server Actions" to create new documents, such as CRM Leads or Project Tasks, directly from the email.

Sources: [addons/mail/__manifest__.py:45-65](addons/mail/__manifest__.py#L45-L65), [addons/test_mail/models/test_mail_models.py:73-85](addons/test_mail/models/test_mail_models.py#L73-L85)

## Conclusion

The Odoo Mail and Messaging System is a robust communication layer that integrates real-time chat with traditional email workflows. By utilizing a mixin-based architecture, it provides consistent messaging, activity tracking, and notification capabilities across the entire application ecosystem.
