---
title: "Server Configuration & Setup"
wiki_page_id: "page-deployment-setup"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [debian/odoo.conf](debian/odoo.conf)
- [odoo/cli/server.py](odoo/cli/server.py)
- [README.md](README.md)
- [addons/mail/__manifest__.py](addons/mail/__manifest__.py)
- [addons/api_doc/__manifest__.py](addons/api_doc/__manifest__.py)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
</details>

# Server Configuration & Setup

The Odoo server manages business applications by connecting a PostgreSQL database to a web-based user interface. You configure the server through a dedicated configuration file, command-line arguments, and module manifests that define how components interact.

Sources: [README.md:1-20](README.md#L1-L20), [odoo/cli/server.py](odoo/cli/server.py)

## Configuration Files

The server uses a configuration file, typically named `odoo.conf`, to define environment-specific settings. This file centralizes database credentials and file system paths required for the server to initialize.

### Core Parameters

| Parameter | Purpose | Default/Example |
| :--- | :--- | :--- |
| `addons_path` | Specifies directory paths containing Odoo modules. | `/usr/lib/python3/dist-packages/odoo/addons` |
| `db_host` | Defines the hostname of the PostgreSQL server. | `False` (Localhost) |
| `db_port` | Defines the port used to connect to PostgreSQL. | `False` (Default 5432) |
| `db_user` | The database user Odoo uses to authenticate. | `odoo` |
| `db_password` | The password for the database user. | `False` |

Sources: [debian/odoo.conf:1-7](debian/odoo.conf#L1-L7)

## Command Line Interface (CLI)

The `odoo/cli/server.py` script acts as the primary entry point for launching the Odoo service. It parses command-line arguments which can override settings defined in the `odoo.conf` file.

### Initialization Flow

The following diagram represents the high-level startup sequence for the Odoo server.

```mermaid
flowchart TD
    Start[Start Odoo Server] --> ParseCLI[Parse CLI Arguments]
    ParseCLI --> LoadConf[Load Configuration File]
    LoadConf --> InitDB[Initialize Database Connection]
    InitDB --> LoadRegistry[Load Module Registry]
    LoadRegistry --> StartHTTP[Start HTTP/RPC Workers]
    StartHTTP --> Ready[Server Ready]
```

The server initializes the database connection using the parameters provided. It then loads the registry by scanning the `addons_path` for installed modules.

Sources: [odoo/cli/server.py](odoo/cli/server.py), [debian/odoo.conf:1-2](debian/odoo.conf#L1-L2)

## Module Manifest Configuration

Every Odoo module contains a `__manifest__.py` file. The server reads this file to determine module metadata, dependencies, and loading behavior.

### Manifest Attributes
*  **depends**: Lists other modules required before this module can load.
*  **data**: Identifies XML and CSV files that the server must load into the database.
*  **auto_install**: If `True`, the server installs this module automatically if all its dependencies are met.
*  **assets**: Defines JavaScript, SCSS, and XML templates used by the web framework.

Sources: [addons/api_doc/__manifest__.py:1-55](addons/api_doc/__manifest__.py#L1-L55), [addons/mail/__manifest__.py:1-250](addons/mail/__manifest__.py#L1-L250)

### Dependency Relationship

The following diagram illustrates how the server interprets module dependencies during setup.

```mermaid
classDiagram
    class BaseModule {
        +String name
        +List depends
        +Boolean auto_install
    }
    class WebModule {
        +List assets
    }
    class API_Doc {
        +auto_install = True
    }
    class Mail {
        +application = True
    }
    BaseModule <|-- WebModule
    WebModule <-- API_Doc : depends
    BaseModule <-- Mail : depends
```

Sources: [addons/api_doc/__manifest__.py:15-18](addons/api_doc/__manifest__.py#L15-L18), [addons/mail/__manifest__.py:35-40](addons/mail/__manifest__.py#L35-L40)

## External Service Integration

### Mail Gateway Setup
The server supports retrieving incoming emails via POP3 or IMAP. You must configure server parameters to allow Odoo to download messages and convert them into document-specific conversations (Chatter).

*  **Supported Protocols**: POP3, IMAP, and encrypted SSL/TLS connections.
*  **Server Actions**: You can assign custom server actions to trigger upon receiving specific emails.

Sources: [addons/mail/__manifest__.py:42-65](addons/mail/__manifest__.py#L42-L65)

### API Documentation
The server provides a dynamic documentation endpoint at `/doc`. It generates this page by inspecting the database models, fields, and methods available in the current registry.

Sources: [addons/api_doc/__manifest__.py:5-13](addons/api_doc/__manifest__.py#L5-L13)

## Development Guidelines

When extending the server configuration or adding modules, you must follow established structural rules:
1.  **Imports**: Use relative imports for local files and absolute imports for Odoo core.
2.  **Naming**: Use snake_case for methods and variables; use PascalCase for model classes.
3.  **Security**: Define access rights in `ir.access.csv` and record rules in XML to control data visibility.

Sources: [skills/odoo-guidelines/SKILL.md:20-50](skills/odoo-guidelines/SKILL.md#L20-L50)

The Odoo server relies on a structured hierarchy of configuration settings starting from the hardware-level `odoo.conf` up to the functional `__manifest__.py` of individual modules. Proper setup ensures database integrity and correct module loading sequences.
