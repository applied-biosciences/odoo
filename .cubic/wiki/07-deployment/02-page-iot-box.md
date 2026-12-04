---
title: "IoT Box Integration"
wiki_page_id: "page-iot-box"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/iot_drivers/controllers/homepage.py](addons/iot_drivers/controllers/homepage.py)
- [addons/iot_drivers/static/src/app/homepage.js](addons/iot_drivers/static/src/app/homepage.js)
- [addons/iot_drivers/views/index.html](addons/iot_drivers/views/index.html)
- [addons/iot_drivers/views/status_display.html](addons/iot_drivers/views/status_display.html)
- [skills/odoo-guidelines/SKILL.md](skills/odoo-guidelines/SKILL.md)
</details>

# IoT Box Integration

IoT Box Integration enables Odoo to communicate with physical devices such as printers, scales, and payment terminals through a dedicated hardware intermediary. The system manages device drivers, network configuration, and secure pairing with Odoo databases.

The integration consists of a localized web server running on the IoT Box hardware (typically a Raspberry Pi) that exposes APIs for configuration and status monitoring. It utilizes the Odoo Web Library (OWL) for its frontend interface and Python-based controllers for hardware management.

## System Architecture

The IoT Box architecture relies on a local Python controller that interacts with the underlying operating system and hardware drivers.

### Architecture Overview
The system follows a client-server model where the IoT Box acts as a server for local hardware and a client to the main Odoo instance.

```mermaid
graph TD
    subgraph IoT_Box_Hardware
        D[Drivers] --> C[Python Controller]
        C --> H[OWL Homepage]
        C --> L[Logs/Status]
    end
    subgraph Odoo_Server
        O[Odoo Database]
    end
    H -- JSON-RPC/HTTP --> C
    C -- Pairing/Data --> O
    O -- Command --> C
```

The IoT Box operates using distinct prefixes for logging and handler management: `iot-logging-` for log entries, `interface-` for hardware interfaces, and `driver-` for specific device drivers.
Sources: [addons/iot_drivers/controllers/homepage.py:46-51](addons/iot_drivers/controllers/homepage.py#L46-L51)

### Interface Components
The local management interface is built using the OWL framework. It includes components for managing Wi-Fi, database connections, and specialized hardware like Six terminals.

| Component | Purpose |
| :--- | :--- |
| `SingleData` | Displays individual system metrics (IP, MAC, Version) |
| `WifiDialog` | Handles network configuration and SSID selection |
| `DatabaseDialog` | Manages the pairing token and server URL |
| `SixTerminalDialog` | Configures payment terminal IDs |
| `DeviceDialog` | Lists and manages connected hardware peripherals |
Sources: [addons/iot_drivers/static/src/app/homepage.js:15-26](addons/iot_drivers/static/src/app/homepage.js#L15-L26)

## Network and Pairing Logic

The IoT Box establishes a secure link with an Odoo database using a pairing code or a multi-part token.

### Connectivity Flow
When an IoT Box starts, it checks for an existing server connection. If none exists and it is in Access Point mode, it directs the user to configure network settings.

```mermaid
sequenceDiagram
    participant User
    participant IoT as IoT Box
    participant Odoo as Odoo Server
    User->>IoT: Access Homepage (/)
    IoT->>IoT: Check Server Status
    alt Not Connected
        IoT-->>User: Show Pairing Code
        User->>Odoo: Enter Pairing Code
        Odoo->>IoT: Send Connection Token
        IoT->>IoT: Save Credentials & Restart
    else Connected
        IoT-->>User: Display Connected Status
    end
```

Sources: [addons/iot_drivers/controllers/homepage.py:171-182](addons/iot_drivers/controllers/homepage.py#L171-L182), [addons/iot_drivers/static/src/app/homepage.js:122-132](addons/iot_drivers/static/src/app/homepage.js#L122-L132)

### Configuration Endpoints
The controller provides several endpoints to manage connectivity state.

*  `/iot_drivers/wifi`: Returns current and available SSIDs.
*  `/iot_drivers/update_wifi`: Configures new Wi-Fi credentials and triggers reconnection.
*  `/iot_drivers/connect_to_server`: Accepts a token containing the Odoo URL, DB UUID, and enterprise code to link the box.
*  `/iot_drivers/clear_credential`: Wipes the stored DB UUID and enterprise code, then restarts the service.
Sources: [addons/iot_drivers/controllers/homepage.py:184-188](addons/iot_drivers/controllers/homepage.py#L184-L188), [addons/iot_drivers/controllers/homepage.py:236-249](addons/iot_drivers/controllers/homepage.py#L236-L249), [addons/iot_drivers/controllers/homepage.py:270-297](addons/iot_drivers/controllers/homepage.py#L270-L297)

## System Management and Maintenance

The integration includes utilities for monitoring system health, logs, and updating the software stack.

### Log Level Management
Log levels can be dynamically adjusted for the root logger, Odoo core, or specific drivers and interfaces. The system automatically resets log levels to `warning` after 7 days to prevent storage saturation from `debug` logs.
Sources: [addons/iot_drivers/controllers/homepage.py:403-410](addons/iot_drivers/controllers/homepage.py#L403-L410)

### Key API Methods

| Method | Type | Description |
| :--- | :--- | :--- |
| `ping` | GET | Returns 'pong' to verify service availability. |
| `odoo_service_restart` | GET | Triggers a restart of the Odoo service on the IoT Box. |
| `get_iot_logs` | GET | Retrieves the last 10,000 lines (max 2MB) of `odoo-server.log`. |
| `update_git_tree` | POST | Triggers a check and update of the git branch for software upgrades. |
| `load_iot_handlers` | GET | Downloads and loads new hardware handlers from the server. |
Sources: [addons/iot_drivers/controllers/homepage.py:101-168](addons/iot_drivers/controllers/homepage.py#L101-L168), [addons/iot_drivers/controllers/homepage.py:347-351](addons/iot_drivers/controllers/homepage.py#L347-L351)

## Security Configuration

The IoT Box implements a strict Content Security Policy (CSP) to protect the management interface.

```python
CONTENT_SECURITY_POLICY = (
    "default-src 'none';"
    "script-src 'self' 'unsafe-eval';"
    "connect-src 'self';"
    "img-src 'self' data:;"
    "style-src 'self';"
    "font-src 'self';"
)
```

The policy allows `unsafe-eval` specifically for OWL template rendering and permits data-scheme images for embedded Bootstrap SVGs. Remote debugging can be toggled via the `/iot_drivers/enable_remote_debug` endpoint, which requires an authentication token.
Sources: [addons/iot_drivers/controllers/homepage.py:56-63](addons/iot_drivers/controllers/homepage.py#L56-L63), [addons/iot_drivers/controllers/homepage.py:262-264](addons/iot_drivers/controllers/homepage.py#L262-L264)

## Conclusion

The IoT Box Integration provides a robust bridge between the Odoo ERP environment and physical hardware. Through its OWL-based interface and comprehensive JSON-RPC API, it allows for seamless network configuration, secure database pairing, and granular driver management. The inclusion of automated log maintenance and remote debugging features ensures long-term operational stability for industrial and retail environments.
