---
title: "Cloud Storage Integration"
wiki_page_id: "page-cloud-storage"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/cloud_storage/models/ir_attachment.py](addons/cloud_storage/models/ir_attachment.py)
- [addons/cloud_storage_azure/models/ir_attachment.py](addons/cloud_storage_azure/models/ir_attachment.py)
- [addons/cloud_storage/models/res_config_settings.py](addons/cloud_storage/models/res_config_settings.py)
- [addons/cloud_storage_azure/models/res_config_settings.py](addons/cloud_storage_azure/models/res_config_settings.py)
- [addons/cloud_storage/models/res_company.py](addons/cloud_storage/models/res_company.py)
</details>

# Cloud Storage Integration

Cloud Storage Integration allows Odoo to offload file attachments from the local database or filestore to external cloud providers. This system provides a unified interface for handling file binary data across different cloud environments, such as Microsoft Azure, while maintaining standard Odoo attachment workflows.

The integration functions by extending the `ir.attachment` model to detect when files should be stored in the cloud. It manages asynchronous uploads, URL generation for public or private access, and configuration settings at the company level to determine storage behavior.

## Core Architecture

The cloud storage system builds upon Odoo's base attachment logic. It introduces a `type` called 'cloud' and utilizes a `cloud_storage_key` to identify objects in external buckets.

### Storage Selection Logic
The system determines whether a file should be stored in the cloud based on configuration parameters. If `cloud_storage_label` is set and the attachment is not already marked as a specific type (like 'url'), the system assigns it to cloud storage.

```mermaid
flowchart TD
    Start[Create Attachment] --> CheckLabel{Is cloud_storage_label set?}
    CheckLabel -- No --> LocalStore[Local Database/Filestore]
    CheckLabel -- Yes --> CheckType{Is type 'url' or 'cloud'?}
    CheckType -- Yes --> KeepType[Keep existing type]
    CheckType -- No --> SetCloud[Set type to 'cloud']
    SetCloud --> CloudFlow[Process Cloud Storage]
```

Sources: [addons/cloud_storage/models/ir_attachment.py:44-55](addons/cloud_storage/models/ir_attachment.py#L44-L55)

### Data Model Extensions
The `ir.attachment` model is enhanced with fields to track cloud metadata and handle binary content differently for cloud-resident files.

| Field | Type | Description |
| :--- | :--- | :--- |
| `cloud_storage_key` | Char | Unique identifier/path for the object in the cloud provider's storage. |
| `cloud_storage_url` | Char | The public or presigned URL used to access the file content. |
| `type` | Selection | Updated to include 'cloud' as a valid storage type. |

Sources: [addons/cloud_storage/models/ir_attachment.py:11-15](addons/cloud_storage/models/ir_attachment.py#L11-L15)

## Cloud Provider Implementations

The integration uses an inheritance pattern where specific providers (like Azure) override base methods to implement their own API logic.

### Azure Integration
The Azure implementation handles specific authentication and URL formatting requirements for Microsoft Azure Blob Storage. It uses a `cloud_storage_azure_account_name` and `cloud_storage_azure_container` to construct resource paths.

```mermaid
sequenceDiagram
    participant Odoo as Odoo Server
    participant Azure as Azure Blob Storage
    Odoo->>Odoo: Generate Unique Key
    Odoo->>Azure: Request Upload (PUT)
    Azure-->>Odoo: Confirmation
    Odoo->>Odoo: Store cloud_storage_key
    Note right of Odoo: URL format: account.blob.core.windows.net/container/key
```

Sources: [addons/cloud_storage_azure/models/ir_attachment.py:20-30](addons/cloud_storage_azure/models/ir_attachment.py#L20-L30), [addons/cloud_storage_azure/models/res_config_settings.py:10-15](addons/cloud_storage_azure/models/res_config_settings.py#L10-L15)

### Binary Data Handling
When an attachment is of type 'cloud', Odoo does not store the raw bits in the `db_datas` field. Instead, it computes the data by fetching it from the generated cloud URL or returning the URL itself depending on the context.

- **Read Operations**: The `datas` field is computed by fetching content from `cloud_storage_url`.
- **Write Operations**: Writing to `datas` triggers the `_cloud_storage_upload` method to sync the new content to the provider.

Sources: [addons/cloud_storage/models/ir_attachment.py:75-90](addons/cloud_storage/models/ir_attachment.py#L75-L90)

## Configuration and Management

Cloud storage behavior is configured globally or per company through the Settings interface.

### Configuration Parameters
Users manage cloud integration via `res.config.settings`. Key settings include the provider type and the specific container/bucket labels.

| Setting | Source | Purpose |
| :--- | :--- | :--- |
| `cloud_storage_provider` | `res.company` | Selection of the provider (e.g., 'azure'). |
| `cloud_storage_azure_container` | `res.config.settings` | The target container name in Azure. |
| `cloud_storage_azure_account_name` | `res.config.settings` | The Azure Storage account identifier. |

Sources: [addons/cloud_storage/models/res_company.py:10-15](addons/cloud_storage/models/res_company.py#L10-L15), [addons/cloud_storage_azure/models/res_config_settings.py:8-12](addons/cloud_storage_azure/models/res_config_settings.py#L8-L12)

### Synchronization Logic
The system ensures that if a cloud storage configuration is removed, the attachments remain accessible or revert to standard behavior. The `_cloud_storage_upload` method is a critical extension point that must be implemented by any provider module to handle the actual data transfer.

```python
def _cloud_storage_upload(self, datas):
    self.ensure_one()
    if self.cloud_storage_key:
        # Specific provider logic (Azure, etc.) handles the actual PUT request
        pass
```

Sources: [addons/cloud_storage/models/ir_attachment.py:110-115](addons/cloud_storage/models/ir_attachment.py#L110-L115)

## Conclusion

Cloud Storage Integration provides a scalable way to manage large volumes of attachments by abstracting provider-specific logic behind the standard Odoo `ir.attachment` model. By utilizing company-level configurations and specific provider modules like `cloud_storage_azure`, the system maintains a consistent user experience while leveraging the durability and cost-effectiveness of cloud object storage.
