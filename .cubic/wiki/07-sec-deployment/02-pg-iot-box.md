---
title: "IoT Box Integration"
wiki_page_id: "pg-iot-box"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/iot\_drivers/controllers/homepage.py](addons/iot_drivers/controllers/homepage.py)
- [addons/iot\_drivers/views/index.html](addons/iot_drivers/views/index.html)
- [addons/iot\_drivers/views/status\_display.html](addons/iot_drivers/views/status_display.html)
- [addons/iot\_drivers/main.py](addons/iot_drivers/main.py)
- [addons/iot\_drivers/connection\_manager.py](addons/iot_drivers/connection_manager.py)
</details>

# IoT Box Integration

IoT Box Integration enables Odoo to communicate with external hardware devices through a dedicated gateway. The system manages device drivers, network configurations, and server connections to ensure seamless data exchange between hardware and the Odoo database.

Sources: [addons/iot_drivers/controllers/homepage.py](addons/iot_drivers/controllers/homepage.py), [addons/iot_drivers/main.py](addons/iot_drivers/main.py)

## Architecture and Components

The IoT Box architecture consists of a web controller, hardware drivers, and a connection manager. The `IotBoxOwlHomePage` controller serves a web-based interface for local configuration.

### Core Logic and Driver Management
The system loads hardware-specific logic via handlers. It distinguishes between supported and unsupported devices, grouping them by type (e.g., printers, scales, payment terminals).

```mermaid
flowchart TD
    A[IoT Box Startup] --> B[Load Interface Handlers]
    B --> C[Identify Connected Hardware]
    C --> D[Load Driver Handlers]
    D --> E{Device Supported?}
    E -- Yes --> F[Register in iot_devices]
    E -- No --> G[Register in unsupported_devices]
```

The diagram shows the sequence of loading hardware interfaces and drivers during system initialization.
Sources: [addons/iot_drivers/controllers/homepage.py:202-212](addons/iot_drivers/controllers/homepage.py#L202-L212), [addons/iot_drivers/main.py](addons/iot_drivers/main.py)

### Connection Management
The `connection_manager` handles the pairing process between the IoT Box and the Odoo server. It uses pairing codes and database tokens to establish a secure link.

Sources: [addons/iot_drivers/connection_manager.py](addons/iot_drivers/connection_manager.py), [addons/iot_drivers/controllers/homepage.py:215-220](addons/iot_drivers/controllers/homepage.py#L215-L220)

## API and Communication

The IoT Box exposes several HTTP and JSON-RPC endpoints for management and data retrieval.

### Endpoint Summary

| Endpoint | Type | Description |
| :--- | :--- | :--- |
| `/iot_drivers/data` | HTTP GET | Retrieves device list, pairing status, and system metadata. |
| `/iot_drivers/connect_to_server` | JSON-RPC POST | Connects the box to a specific Odoo database using a token. |
| `/iot_drivers/wifi` | HTTP GET | Lists current and available WiFi networks. |
| `/iot_drivers/log_levels_update` | JSON-RPC POST | Updates logging verbosity for specific handlers. |
| `/iot_drivers/iot_logs` | HTTP GET | Returns the last 10,000 lines of the Odoo server log. |

Sources: [addons/iot_drivers/controllers/homepage.py:100-360](addons/iot_drivers/controllers/homepage.py#L100-L360)

### Connection Flow
When you connect the box to an Odoo server, the controller parses a token containing the URL, database UUID, and enterprise code.

```mermaid
sequenceDiagram
    participant User as "User Interface"
    participant Box as "IoT Box Controller"
    participant Helpers as "System Helpers"
    User->>Box: POST /iot_drivers/connect_to_server (token)
    Box->>Helpers: parse_url(token)
    Helpers-->>Box: configuration data
    Box->>Helpers: save_conf_server(...)
    Box->>Helpers: odoo_restart(1)
    Note right of Box: System restarts with new config
```

This diagram illustrates the workflow for establishing a permanent connection to an Odoo server.
Sources: [addons/iot_drivers/controllers/homepage.py:328-356](addons/iot_drivers/controllers/homepage.py#L328-L356)

## Configuration and Maintenance

The system allows dynamic updates to its environment and logging capabilities.

### Log Management
You can adjust log levels for the root logger, Odoo core, or individual drivers and interfaces. The system automatically resets log levels to `warning` after seven days to prevent storage issues.
Sources: [addons/iot_drivers/controllers/homepage.py:363-440](addons/iot_drivers/controllers/homepage.py#L363-L440)

### Network Configuration
The IoT Box manages network interfaces, including Ethernet and WiFi. It generates QR codes for quick WiFi connection and URL access.

```python
# Network interface retrieval logic
@system.rpi_only
def get_network_interfaces():
    network_interfaces = []
    ssid = wifi.get_current() or wifi.get_access_point_ssid()
    for iface_id in netifaces.interfaces():
        if iface_id == 'lo' or 'tailscale' in iface_id:
            continue  
        is_wifi = 'wlan' in iface_id
        # ... logic to extract IP addresses ...
```

Sources: [addons/iot_drivers/controllers/homepage.py:65-80](addons/iot_drivers/controllers/homepage.py#L65-L80)

## User Interface

The integration provides two primary web views:
1.  **Homepage (`index.html`)**: Used for overall box configuration and status monitoring.
2.  **Status Display (`status_display.html`)**: A simplified view designed for persistent monitoring of box health and connectivity.

The UI is built using the OWL framework and follows strict Content Security Policy (CSP) headers to prevent unauthorized script execution.
Sources: [addons/iot_drivers/views/index.html](addons/iot_drivers/views/index.html), [addons/iot_drivers/views/status_display.html](addons/iot_drivers/views/status_display.html), [addons/iot_drivers/controllers/homepage.py:53-61](addons/iot_drivers/controllers/homepage.py#L53-L61)

## Conclusion

IoT Box Integration provides a robust gateway for hardware automation. It centralizes driver management through the `iot_drivers` module and ensures persistence through a managed connection to Odoo server instances. Developers can extend functionality by adding handlers to the `drivers` or `interfaces` directories.
