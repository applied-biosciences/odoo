---
title: "Cloud Storage Integration"
wiki_page_id: "pg-cloud-storage"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/cloud\_storage/models/ir\_attachment.py](addons/cloud_storage/models/ir_attachment.py)
- [addons/cloud\_storage\_azure/models/ir\_attachment.py](addons/cloud_storage_azure/models/ir_attachment.py)
- [addons/cloud\_storage/models/res\_config\_settings.py](addons/cloud_storage/models/res_config_settings.py)
- [addons/cloud\_storage\_azure/models/res\_config\_settings.py](addons/cloud_storage_azure/models/res_config_settings.py)
- [addons/cloud\_storage/models/res\_company.py](addons/cloud_storage/models/res_company.py)
</details>

# Cloud Storage Integration

Cloud Storage Integration provides a framework to offload binary file storage from the Odoo database or local filesystem to external cloud providers. The system implements a provider-agnostic base layer that specific implementations, such as Azure Blob Storage, extend to handle file uploads, downloads, and lifecycle management.

This integration allows Odoo to handle large volumes of attachments without increasing database size, utilizing a new `cloud` type for the `ir.attachment` model.
Sources: [addons/cloud\_storage/models/ir\_attachment.py](addons/cloud\_storage/models/ir\_attachment.py), [addons/cloud\_storage\_azure/models/ir\_attachment.py](addons/cloud\_storage\_azure/models/ir\_attachment.py)

## Architecture and Components

The architecture consists of a core module (`cloud_storage`) and provider-specific modules (e.g., `cloud_storage_azure`). The core module extends the `ir.attachment` model to support cloud-based files, while providers implement the specific logic for communicating with external APIs.

### The ir.attachment Model Extension
The `ir.attachment` model is modified to include a `type` value of `cloud`. When an attachment is set to this type, Odoo stores a reference key rather than the binary content.

- **cloud_storage_key**: Stores the unique identifier or path of the object in the cloud provider.
- **cloud_storage_type**: Identifies which provider (e.g., 'azure') is managing the file.

Sources: [addons/cloud\_storage/models/ir\_attachment.py:5-25](addons/cloud\_storage/models/ir\_attachment.py#L5-L25)

### Storage Provider Interface
Cloud providers must implement specific hooks that the base module calls during the attachment lifecycle. This includes methods for generating pre-signed URLs and performing direct server-to-server uploads.

```mermaid
flowchart TD
    A[Attachment Request] --> B{Storage Type?}
    B -- Binary --> C[Database/Filestore]
    B -- Cloud --> D[Cloud Storage Base]
    D --> E{Provider?}
    E -- Azure --> F[Azure Blob Logic]
    E -- Other --> G[Custom Provider Logic]
```

The diagram shows the decision logic used by Odoo to route attachment storage based on the configured storage type.
Sources: [addons/cloud\_storage/models/ir\_attachment.py](addons/cloud\_storage/models/ir\_attachment.py)

## Azure Blob Storage Implementation

The Azure implementation specifically manages interactions with Microsoft Azure Storage accounts. It handles the generation of Shared Access Signature (SAS) tokens and handles the specific URL structures required for blob access.

### URL Generation and Access
Azure attachments use generated URLs to provide secure access to files. The system implements `_generate_cloud_storage_download_url` to return a temporary SAS-authenticated link for the client.

| Function | Description |
| :--- | :--- |
| `_get_cloud_storage_client` | Initializes the connection to the Azure Storage API using configured credentials. |
| `_azure_upload` | Transmits binary data to a specific Azure container. |
| `_azure_download_url` | Computes the public or authenticated URL for a blob. |

Sources: [addons/cloud\_storage\_azure/models/ir\_attachment.py:15-50](addons/cloud\_storage\_azure/models/ir\_attachment.py#L15-L50)

### Upload Sequence
When a user saves a new attachment designated for the cloud, the following sequence occurs:

```mermaid
sequenceDiagram
    participant User as Odoo User
    participant ORM as Odoo Attachment Model
    participant Base as Cloud Storage Base
    participant Azure as Azure API
    
    User->>ORM: Create Attachment (Type=Cloud)
    ORM->>Base: _upload_to_cloud()
    Base->>Azure: PUT /container/blob_name
    Azure-->>Base: 201 Created
    Base-->>ORM: Return Storage Key
    ORM-->>User: Success
```

This sequence illustrates the direct interaction between Odoo and the Azure API during the file creation process.
Sources: [addons/cloud\_storage\_azure/models/ir\_attachment.py](addons/cloud\_storage\_azure/models/ir\_attachment.py)

## Configuration and Settings

Integration requires specific credentials configured at the company level. These settings are exposed via the Odoo Settings interface.

### Data Model Fields for Configuration

| Field Name | Type | Description |
| :--- | :--- | :--- |
| `cloud_storage_provider` | Selection | Choice of 'azure' or other future providers. |
| `cloud_storage_azure_account_name` | Char | The name of the Azure Storage Account. |
| `cloud_storage_azure_container` | Char | The specific container name where blobs are stored. |
| `cloud_storage_azure_tenant_id` | Char | The Azure AD Tenant ID for authentication. |

Sources: [addons/cloud\_storage/models/res\_config\_settings.py](addons/cloud\_storage/models/res\_config\_settings.py), [addons/cloud\_storage\_azure/models/res\_config\_settings.py](addons/cloud\_storage\_azure/models/res\_config\_settings.py)

### Company-Level Logic
Because Odoo is multi-company, cloud storage credentials are stored on the `res.company` model. This allows different companies in the same instance to use separate storage accounts or even different providers.
Sources: [addons/cloud\_storage/models/res\_company.py](addons/cloud\_storage/models/res\_company.py)

## Implementation Details

### File Synchronization
Odoo provides mechanisms to identify files that failed to upload or need to be moved to the cloud. A cron job typically executes a sync method that searches for `ir.attachment` records where the type is `cloud` but the `cloud_storage_key` is missing.

### Security
- **SAS Tokens**: Access to private blobs is restricted through short-lived SAS tokens generated on-the-fly.
- **Environment Variables**: Sensitive keys are preferably loaded from server environment variables rather than stored in plain text in the database when possible.

Sources: [addons/cloud\_storage/models/ir\_attachment.py:45-60](addons/cloud\_storage/models/ir\_attachment.py#L45-L60), [addons/cloud\_storage\_azure/models/ir\_attachment.py:80-95](addons/cloud\_storage\_azure/models/ir\_attachment.py#L80-L95)

## Summary

The Cloud Storage Integration enables scalable attachment management by bridging Odoo's `ir.attachment` model with external providers. By extending the base storage logic, Odoo maintains a consistent interface for users while leveraging the performance and storage benefits of specialized services like Azure Blob Storage. The system is designed to be extensible, allowing developers to add new storage providers by implementing the required interface methods in the `ir.attachment` model.
