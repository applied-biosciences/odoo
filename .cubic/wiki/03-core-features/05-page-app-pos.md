---
title: "Point of Sale (PoS)"
wiki_page_id: "page-app-pos"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/point\_of\_sale/\_\_manifest\_\_.py](addons/point_of_sale/__manifest__.py)
- [addons/point\_of\_sale/README.md](addons/point_of_sale/README.md)
- [addons/pos\_restaurant/\_\_manifest\_\_.py](addons/pos_restaurant/__manifest__.py)
- [addons/pos\_self\_order/\_\_manifest\_\_.py](addons/pos_self_order/__manifest__.py)
- [addons/point\_of\_sale/static/src/backend/lna\_checklist/lna_checklist.xml](addons/point_of_sale/static/src/backend/lna_checklist/lna_checklist.xml)
- [addons/pos\_sale/\_\_manifest\_\_.py](addons/pos_sale/__manifest__.py)

</details>

# Point of Sale (PoS)

The Point of Sale (PoS) module provides a web-based interface for managing retail checkouts and restaurant operations. It functions as a specialized frontend for Odoo that operates both online and offline, ensuring continuous service during internet disconnections.

The system integrates directly with Odoo’s inventory, accounting, and sales modules. This integration enables real-time stock tracking, automatic posting to the General Ledger, and unified data management across multiple shop locations.

Sources: [addons/point\_of\_sale/README.md](addons/point\_of\_sale/README.md), [addons/point\_of\_sale/\_\_manifest\_\_.py:1-15](addons/point\_of\_sale/\_\_manifest\_\_.py#L1-L15)

## System Architecture

The PoS architecture consists of a backend Odoo server and a frontend web application. The frontend runs in modern web browsers and supports various hardware configurations, including touchscreens, tablets, and industrial PoS terminals.

### Core Components

| Component | Description |
| :--- | :--- |
| **PoS UI** | A web application built for productivity, supporting parallel orders and fast product searching. |
| **Local Network Access (LNA)** | A feature for Chromium-based browsers that allows direct communication with local network devices without SSL certificates. |
| **Proxy API** | Interfaces with hardware peripherals like scales and cashboxes. |
| **Self-Order** | An extension allowing customers to view menus and order via smartphones. |

Sources: [addons/point\_of\_sale/README.md](addons/point\_of\_sale/README.md), [addons/point\_of\_sale/static/src/backend/lna\_checklist/lna\_checklist.xml:7-15](addons/point\_of\_sale/static/src/backend/lna\_checklist/lna\_checklist.xml#L7-L15), [addons/pos\_self\_order/\_\_manifest\_\_.py:1-5](addons/pos\_self\_order/\_\_manifest\_\_.py#L1-L5)

### Hardware Integration Flow

The following diagram illustrates how the PoS UI interacts with local hardware via Local Network Access (LNA).

```mermaid
flowchart TD
    UI[PoS Web Interface] -->|LNA Protocol| Browser[Chromium Browser]
    Browser -->|Direct IP| Printer[Epson ePOS Printer]
    Browser -->|Proxy API| Peripherals[Scales/Cashboxes]
    UI -->|Sync| Server[Odoo Backend Server]
    Server -->|Update| DB[(PostgreSQL Database)]
```

Sources: [addons/point\_of\_sale/static/src/backend/lna\_checklist/lna\_checklist.xml:7-15](addons/point\_of\_sale/static/src/backend/lna\_checklist/lna\_checklist.xml#L7-L15), [addons/point\_of\_sale/README.md](addons/point\_of\_sale/README.md)

## Functional Modules

The PoS system extends its core functionality through several specialized modules.

### Restaurant Management
The `pos_restaurant` module adds features specific to hospitality environments:
*  **Bill Printing:** Prints a receipt before the final payment is processed.
*  **Bill Splitting:** Divides a single order into multiple separate orders.
*  **Kitchen Printing:** Sends order updates directly to bar or kitchen printers.
*  **Floor Management:** Manages table layouts and restaurant floors.

Sources: [addons/pos\_restaurant/\_\_manifest\_\_.py:10-20](addons/pos\_restaurant/\_\_manifest\_\_.py#L10-L20)

### Sales Integration
The `pos_sale` module links the PoS to the standard Sales application. It introduces a custom Sales Team for PoS, allowing managers to view and analyze retail sales within the broader sales reporting framework.

Sources: [addons/pos\_sale/\_\_manifest\_\_.py:10-15](addons/pos\_sale/\_\_manifest\_\_.py#L10-L15)

### Self-Ordering System
The `pos_self_order` module enables a kiosk mode or smartphone-based ordering. It allows customers to scan a QR code to view the menu and place orders directly, reducing staff workload.

Sources: [addons/pos\_self\_order/\_\_manifest\_\_.py:1-5](addons/pos\_self\_order/\_\_manifest\_\_.py#L1-L5)

## Technical Configuration

### Local Network Access (LNA) Setup
LNA allows the browser to communicate with local devices (like Epson ePOS printers) without importing certificates.

1.  **Browser Requirement:** Use a Chromium-based browser (Chrome, Brave, Edge) above version 142.
2.  **Printer Configuration:**
  *  Connect the printer via Ethernet.
  *  Disable "Redirect HTTP to HTTPS" in the printer's SSL/TLS settings.
  *  Enable the **ePOS-print** service in the printer configuration panel.
3.  **Odoo Activation:**
  *  For versions before 19.1: Set the system parameter `point_of_sale.use_lna` to `1`.
  *  For versions 19.1 and above: Enable "Use Local Network Access" in the printer configuration.

Sources: [addons/point\_of\_sale/static/src/backend/lna\_checklist/lna\_checklist.xml:7-140](addons/point\_of\_sale/static/src/backend/lna\_checklist/lna\_checklist.xml#L7-L140)

### Asset Management
The PoS uses a specific asset loading strategy defined in the module manifest. Assets are split into backend views and the frontend "App" environment.

```mermaid
graph TD
    subgraph Assets_Loading
    A[web.assets_backend] -->|Loads| B[Dashboard/Kanban/Tours]
    C[point_of_sale._assets_pos] -->|Loads| D[PoS UI App]
    E[point_of_sale.customer_display_assets] -->|Loads| F[Customer Facing Screen]
    end
```

Sources: [addons/point\_of\_sale/\_\_manifest\_\_.py:80-160](addons/point\_of\_sale/\_\_manifest\_\_.py#L80-L160)

## Data Management and Integration

PoS ensures data consistency through automated background processes:
*  **Inventory:** Sales automatically trigger stock moves in the warehouse management system.
*  **Accounting:** Daily sales and cash movements post entries to the General Ledger automatically.
*  **Global Strategy:** Pricing strategies and promotions applied in the backend propagate to selected stores instantly.

Sources: [addons/point\_of\_sale/README.md](addons/point\_of\_sale/README.md)

## Summary

The Point of Sale system is a robust, offline-capable retail and restaurant solution. It bridges the gap between physical storefronts and the Odoo ERP backend, providing direct hardware integration through LNA and extensive customization via restaurant and self-service modules.
