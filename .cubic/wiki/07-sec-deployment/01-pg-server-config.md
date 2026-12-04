---
title: "Server Configuration & Setup"
wiki_page_id: "pg-server-config"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [odoo/cli/server.py](odoo/cli/server.py)
- [odoo/tools/config.py](odoo/tools/config.py)
- [debian/odoo.conf](debian/odoo.conf)
- [README.md](README.md)
- [addons/mail/__manifest__.py](addons/mail/__manifest__.py)
- [skills/odoo-git/SKILL.md](skills/odoo-git/SKILL.md)
</details>

# Server Configuration & Setup

Server Configuration & Setup manages the environment, parameters, and initialization routines required to execute the Odoo application suite. The system centralizes configuration through command-line interfaces and configuration files to control database connections, networking, and addon paths.

Odoo integrates various business applications such as CRM, Website Builder, and Accounting into a unified ERP framework. Proper server setup ensures these modules communicate via a shared mail gateway, bus service, and database backend.
Sources: [README.md:1-21](README.md#L1-L21), [addons/mail/__manifest__.py:1-40](addons/mail/__manifest__.py#L1-L40)

## Configuration Management

The Odoo configuration system loads parameters from multiple sources, including a dedicated configuration file and command-line arguments. The `configmanager` class in `odoo/tools/config.py` handles the parsing and storage of these settings.

### Initialization Flow

When the Odoo server starts, it follows a structured sequence to determine its operating state:
1. The Command Line Interface (CLI) receives initial parameters.
2. The `configmanager` parses the configuration file (e.g., `debian/odoo.conf`).
3. Command-line arguments override settings from the configuration file.
4. The system validates database and addon paths.

```mermaid
flowchart TD
    Start[Start Server] --> CLI[Parse CLI Args]
    CLI --> LoadConf[Read odoo.conf]
    LoadConf --> Merge[Merge & Override Params]
    Merge --> Validate[Validate Paths & DB]
    Validate --> Init[Initialize Modules]
```

The diagram shows the hierarchical loading of configuration parameters during server startup.
Sources: [odoo/cli/server.py](odoo/cli/server.py), [odoo/tools/config.py](odoo/tools/config.py), [debian/odoo.conf](debian/odoo.conf)

### Core Parameters

The configuration file defines essential behavior for the server, ranging from security settings to performance limits.

| Parameter | Description | Default/Example |
| :--- | :--- | :--- |
| `admin_passwd` | Master password for database management tasks. | `admin` |
| `db_host` | The hostname or IP address of the database server. | `False` (Local) |
| `db_port` | The port used to connect to the database. | `False` (Default 5432) |
| `db_user` | The database user Odoo uses to connect. | `odoo` |
| `db_password` | The password for the database user. | `False` |
| `addons_path` | A comma-separated list of directories containing Odoo addons. | `/usr/lib/python3/dist-packages/odoo/addons` |
| `logfile` | The file path for server logs. | `/var/log/odoo/odoo-server.log` |

Sources: [debian/odoo.conf:2-15](debian/odoo.conf#L2-L15), [odoo/tools/config.py](odoo/tools/config.py)

## Network & Connectivity

Odoo utilizes specific ports and protocols to handle web traffic and inter-module communication.

### Web and Mail Services
The server exposes a web interface, typically on port 8069, and manages incoming/outgoing communications through a mail gateway. The mail gateway supports POP3 and IMAP servers for downloading emails into Odoo documents such as CRM Leads or HR Applicants.

```mermaid
sequenceDiagram
    participant Ext as External Email Server
    participant Mail as Odoo Mail Gateway
    participant DB as Odoo Database
    Ext->>Mail: Inbound Email (POP3/IMAP)
    Mail->>DB: Create/Update Document (Lead/Task)
    DB-->>Mail: Acknowledge
    Mail-->>Ext: SSL/TLS Connection Closed
```

This sequence represents the flow of incoming data through the mail gateway during server operation.
Sources: [addons/mail/__manifest__.py:42-65](addons/mail/__manifest__.py#L42-L65), [debian/odoo.conf:19-20](debian/odoo.conf#L19-L20)

### Security and Protocol
*  **SSL/TLS**: The system supports encrypted connections for mail servers (POP3S/IMAPS).
*  **Master Password**: The `admin_passwd` setting protects the `/web/database/manager` interface.
*  **Log Management**: Logging parameters control the verbosity and destination of server activity reports.

Sources: [addons/mail/__manifest__.py:45-50](addons/mail/__manifest__.py#L45-L50), [debian/odoo.conf:2-5](debian/odoo.conf#L2-L5)

## Addon Path Configuration

Addons provide the core functionality of Odoo. The server must be configured with an `addons_path` that includes both core modules and custom repositories.

1.  **Core Addons**: Located within the Odoo installation directory (e.g., `odoo/addons`).
2.  **Community/Custom Addons**: Additional paths specified in the configuration file.
3.  **Enterprise Addons**: Proprietary modules often stored in a sibling repository.

When contributing to these modules, developers must follow strict Git conventions, including specific commit message tags like `[ADD]` for new modules or `[FIX]` for bug fixes.
Sources: [debian/odoo.conf:6](debian/odoo.conf#L6), [skills/odoo-git/SKILL.md:40-65](skills/odoo-git/SKILL.md#L40-L65), [addons/mail/__manifest__.py:110-150](addons/mail/__manifest__.py#L110-L150)

## Summary

Server Configuration & Setup provides the foundation for Odoo's integrated business applications. By managing database credentials, addon paths, and network protocols through a centralized configuration manager, the system ensures stable and secure operations. Administrators must correctly define the `admin_passwd`, `db_user`, and `addons_path` to initialize the environment and enable seamless integration between modules like Discuss, CRM, and Website.
Sources: [README.md:1-15](README.md#L1-L15), [odoo/tools/config.py](odoo/tools/config.py), [debian/odoo.conf](debian/odoo.conf)
