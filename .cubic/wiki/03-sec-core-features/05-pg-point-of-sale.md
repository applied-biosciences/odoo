---
title: "Point of Sale (PoS)"
wiki_page_id: "pg-point-of-sale"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/point\_of\_sale/\_\_manifest\_\_.py](addons/point_of_sale/__manifest__.py)
- [addons/point\_of\_sale/README.md](addons/point_of_sale/README.md)
- [addons/pos\_sale/\_\_manifest\_\_.py](addons/pos_sale/__manifest__.py)
- [addons/pos\_restaurant/\_\_manifest\_\_.py](addons/pos_restaurant/__manifest__.py)
- [addons/pos\_self\_order/\_\_manifest\_\_.py](addons/pos_self_order/__manifest__.py)
- [addons/point\_of\_sale/static/src/backend/lna_checklist/lna_checklist.xml](addons/point_of_sale/static/src/backend/lna_checklist/lna_checklist.xml)
</details>

# Point of Sale (PoS)

Point of Sale (PoS) is a web-based application that manages checkouts and payments for shops and restaurants. It functions both online and offline, enabling transaction processing even during internet disconnections. The system integrates directly with Odoo's inventory and accounting modules to provide real-time statistics and G/L postings.

The PoS UI is designed for productivity, supporting multiple parallel orders and touch-enabled devices like iPads and tablets. It uses a clean web interface that requires no specific local installation, allowing rapid deployment of new stores via a standard web browser.

Sources: [addons/point\_of\_sale/README.md:3-37](addons/point\_of\_sale/README.md#L3-L37), [addons/point\_of\_sale/\_\_manifest\_\_.py:5-7](addons/point\_of\_sale/\_\_manifest\_\_.py#L5-L7)

## Architecture and Core Modules

The PoS system consists of a base module and several specialized extensions that add functionality for different business environments.

### Module Dependencies
The `point_of_sale` module relies on several core Odoo components to function:
*  **Product & Inventory:** Manages product data, hierarchical categories, and stock availability.
*  **Account:** Handles payment methods, journal entries, and automated invoicing.
*  **Resource:** Manages human resources and work hours.
*  **IoT & Hardware:** Supports barcode scanners, scales, and printers through IoT and WebSerial integration.

Sources: [addons/point\_of\_sale/\_\_manifest\_\_.py:8-19](addons/point\_of\_sale/\_\_manifest\_\_.py#L8-L19), [addons/point\_of\_sale/README.md:46-77](addons/point\_of\_sale/README.md#L46-L77)

### Extension Ecosystem
The system is modular, with specific addons extending the base PoS functionality:

| Module | Feature Set |
| :--- | :--- |
| **pos\_restaurant** | Table management, bill splitting, and kitchen/bar printing updates. |
| **pos\_sale** | Links PoS to the Sales module and adds custom Sales Team management. |
| **pos\_self\_order** | Allows customers to view menus and order via QR codes on smartphones. |

Sources: [addons/pos\_restaurant/\_\_manifest\_\_.py:8-15](addons/pos\_restaurant/\_\_manifest\_\_.py#L8-L15), [addons/pos\_sale/\_\_manifest\_\_.py:9-12](addons/pos\_sale/\_\_manifest\_\_.py#L9-L12), [addons/pos\_self\_order/\_\_manifest\_\_.py:2-3](addons/pos\_self\_order/\_\_manifest\_\_.py#L2-L3)

The following diagram illustrates the relationship between the PoS core and its primary extensions:

```mermaid
flowchart TD
    subgraph Core
        POS[point_of_sale]
    end
    subgraph Extensions
        RES[pos_restaurant]
        SALE[pos_sale]
        SELF[pos_self_order]
    end
    subgraph External_Deps
        INV[product/inventory]
        ACC[account]
        IOT[iot_webserial]
    end
    POS --> INV
    POS --> ACC
    POS --> IOT
    RES --> POS
    SALE --> POS
    SELF --> RES
```

The diagram shows how `pos_restaurant` and `pos_sale` depend on the core PoS, while `pos_self_order` builds upon the restaurant extension.

## Hardware Integration and LNA

The system supports hardware integration through Local Network Access (LNA). This feature allows Chromium-based browsers to communicate directly with local devices like Epson ePOS printers without importing SSL certificates.

### Printer Configuration Requirements
For LNA to function correctly, the following environment checks must be satisfied:
1.  **Browser:** Must be Chromium-based (Chrome, Brave, Edge, etc.) and above version 142.
2.  **Network:** Access to the router is required to set static local IP addresses.
3.  **Printer Firmware:** Must be updated to the latest version for ePOS support.
4.  **Protocol Settings:** The "Redirect HTTP to HTTPS" setting must be disabled in the printer configuration, while keeping TLS enabled.
5.  **Service Status:** The `ePOS-print` service must be enabled on the printer.

Sources: [addons/point\_of\_sale/static/src/backend/lna_checklist/lna_checklist.xml:10-85](addons/point\_of\_sale/static/src/backend/lna_checklist/lna_checklist.xml#L10-L85)

### Data Flow for Local Network Access
LNA facilitates direct communication between the client-side application and local hardware.

```mermaid
sequenceDiagram
    participant Browser as "Chromium Browser"
    participant Router as "Local Router"
    participant Printer as "ePOS Printer"
    participant DB as "Odoo Database"
    
    Browser->>DB: Check point_of_sale.use_lna
    DB-->>Browser: LNA Enabled
    Browser->>Router: Resolve Printer IP
    Router-->>Browser: 192.168.x.x
    Browser->>Printer: HTTP Request (LNA Prompt)
    Note over Browser: User clicks "Allow"
    Browser->>Printer: Send XML Print Data
    Printer-->>Browser: Status OK
```

The sequence shows how the browser interacts directly with the local printer once the system parameter is set in the Odoo database.

Sources: [addons/point\_of\_sale/static/src/backend/lna_checklist/lna_checklist.xml:90-130](addons/point\_of\_sale/static/src/backend/lna_checklist/lna_checklist.xml#L90-L130)

## User Interface and Assets

The PoS UI is a single-page application (SPA) built using the Owl framework. Assets are strictly organized to separate backend logic from the frontend PoS UI.

### Asset Bundles
*  **web.assets\_backend:** Contains dashboard styles and kanban views used in the Odoo backend.
*  **point\_of\_sale.\_assets\_pos:** The main bundle for the PoS UI, including Owl, module loaders, and PoS-specific logic.
*  **point\_of\_sale.customer\_display\_assets:** Specific assets for the customer-facing display.
*  **pos\_self\_order.assets:** Assets required for the self-ordering mobile interface.

Sources: [addons/point\_of\_sale/\_\_manifest\_\_.py:98-190](addons/point\_of\_sale/\_\_manifest\_\_.py#L98-L190), [addons/pos\_self\_order/\_\_manifest\_\_.py:46-60](addons/pos\_self\_order/\_\_manifest\_\_.py#L46-L60)

### Interface Components
The PoS UI includes several dedicated components to streamline the checkout process:
*  **Blazing fast search:** Filters across hierarchical categories and product lists.
*  **Multiple Parallel Orders:** Allows users to switch between different active orders.
*  **Offline Mode:** Uses the `offline_plugin.js` to manage data consistency when the connection is lost.

Sources: [addons/point\_of\_sale/README.md:31-44](addons/point\_of\_sale/README.md#L31-L44), [addons/point\_of\_sale/\_\_manifest\_\_.py:133](addons/point\_of\_sale/\_\_manifest\_\_.py#L133)

## Restaurant Features

The `pos_restaurant` module adds specialized capabilities for hospitality environments. It enables users to print bills before payment, split complex orders among multiple customers, and route specific items to different printers (e.g., bar vs. kitchen).

```mermaid
flowchart TD
    Order[Customer Order] --> Split{Split Order?}
    Split -- Yes --> OrderA[Order A]
    Split -- Yes --> OrderB[Order B]
    OrderA --> Kitchen[Kitchen Printer]
    OrderB --> Kitchen
    OrderA --> Bar[Bar Printer]
    OrderB --> Bar
    Kitchen --> Bill[Pre-payment Bill]
    Bar --> Bill
    Bill --> Payment[Checkout/Payment]
```

The flowchart depicts the flow of an order through splitting and specialized printing before reaching final payment.

Sources: [addons/pos\_restaurant/\_\_manifest\_\_.py:8-15](addons/pos\_restaurant/\_\_manifest\_\_.py#L8-L15)

## Conclusion

The Odoo Point of Sale system is a robust, integrated retail solution that balances web-based flexibility with hardware-level performance. By utilizing modular extensions and direct local network communication via LNA, it provides a tailored experience for both retail and restaurant sectors while maintaining synchronization with central inventory and accounting.
