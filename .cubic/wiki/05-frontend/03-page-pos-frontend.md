---
title: "Point of Sale Frontend"
wiki_page_id: "page-pos-frontend"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/point\_of\_sale/\_\_manifest\_\_.py](addons/point_of_sale/__manifest__.py)
- [addons/pos\_self\_order/\_\_manifest\_\_.py](addons/pos_self_order/__manifest__.py)
- [skills/odoo-web-guidelines/SKILL.md](skills/odoo-web-guidelines/SKILL.md)
- [addons/sale/\_\_manifest\_\_.py](addons/sale/__manifest__.py)
- [addons/website\_sale/\_\_manifest\_\_.py](addons/website_sale/__manifest__.py)
</details>

# Point of Sale Frontend

Point of Sale (PoS) Frontend handles checkouts and payments for shops and restaurants through a web-based interface. It integrates with the Odoo backend to synchronize sales, inventory, and accounting data while providing a specialized UI for retail environments.

The frontend is built using the Owl framework and organizes assets into specific bundles for the main UI, customer displays, and self-ordering systems. It supports offline capabilities and hardware integration through various plugins.

Sources: [addons/point_of_sale/__manifest__.py:5](addons/point_of_sale/__manifest__.py#L5), [README.md](README.md)

## Architecture and Asset Management

The PoS frontend organizes its codebase into distinct directories within the `static/src` folder. Files located in `static/src/app` are loaded specifically for the PoS UI, while those in `static/src/backend` are used for backend views and configuration.

### Asset Bundles

The system uses specific asset bundles to load the required JavaScript, Owl templates, and SCSS for different operation modes:

| Bundle Name | Purpose |
| :--- | :--- |
| `point_of_sale._assets_pos` | Primary bundle containing the core logic, Owl framework, and retail components. |
| `point_of_sale.assets_prod` | Production bundle that includes the main entry point (`main.js`) to boot the app. |
| `point_of_sale.customer_display_assets` | Specialized assets for the secondary customer-facing display. |
| `pos_self_order.assets` | Assets for the self-ordering interface, allowing customers to order via smartphones. |

Sources: [addons/point_of_sale/__manifest__.py:127-133](addons/point_of_sale/__manifest__.py#L127-L133), [addons/point_of_sale/__manifest__.py:221-224](addons/point_of_sale/__manifest__.py#L221-L224), [addons/pos_self_order/__manifest__.py:52](addons/pos_self_order/__manifest__.py#L52)

### Dependency Flow

The following diagram illustrates how the frontend bundles inherit and include core framework components:

```mermaid
flowchart TD
    A[web._assets_core] --> B[point_of_sale.base_app]
    C[web._assets_bootstrap_backend] --> B
    B --> D[point_of_sale._assets_pos]
    E[point_of_sale.payment_terminals] --> D
    D --> F[point_of_sale.assets_prod]
    G[pos_self_order/static/src/app/main.js] --> F
```

Sources: [addons/point_of_sale/__manifest__.py:175-190](addons/point_of_sale/__manifest__.py#L175-L190), [addons/point_of_sale/__manifest__.py:221-230](addons/point_of_sale/__manifest__.py#L221-L230)

## Core Components and Framework

The PoS frontend utilizes the Owl framework and specialized plugins to manage state and hardware communication.

### Implementation Guidelines
Developers must follow specific house rules for PoS frontend code:
*  **Organization**: Files are organized by feature rather than type.
*  **Owl Framework**: The UI uses Owl templates (XML), JavaScript, and SCSS.
*  **Avoid Patching**: Developers should avoid patching existing JavaScript code when extending behavior.
*  **Getters**: The use of computed value getters in classes or components is discouraged.

Sources: [skills/odoo-web-guidelines/SKILL.md:15-28](skills/odoo-web-guidelines/SKILL.md#L15-L28)

### Key Frontend Plugins
The application extends its functionality through a plugin architecture:
*  **Offline Plugin**: Manages data persistence and synchronization when the network is unavailable.
*  **Barcode Plugin**: Interfaces with `barcodes.js` and `barcodes_gs1_nomenclature` to parse scanner input.
*  **Bus Plugin**: Handles real-time communication via the Odoo Bus service.
*  **Hardware Interface**: Uses `iot_webserial` for direct serial device communication.

Sources: [addons/point_of_sale/__manifest__.py:186](addons/point_of_sale/__manifest__.py#L186), [addons/point_of_sale/__manifest__.py:214-220](addons/point_of_sale/__manifest__.py#L214-L220), [addons/point_of_sale/__manifest__.py:246](addons/point_of_sale/__manifest__.py#L246)

## UI Subsystems

The frontend includes multiple specialized interfaces beyond the standard cashier view.

### Customer Display
The Customer Display is a read-only interface that shows order totals and promotions to the customer. It uses a specific root component (`customer_display/root.js`) and localized hooks such as `time_hook.js`.

Sources: [addons/point_of_sale/__manifest__.py:257-270](addons/point_of_sale/__manifest__.py#L257-L270)

### Self-Order Interface
The `pos_self_order` module provides a mobile-optimized frontend for customers to browse the menu and place orders.

```mermaid
sequenceDiagram
    participant Cust as "Customer Smartphone"
    participant QR as "QR Code System"
    participant PoS as "PoS Frontend"
    Cust->>QR: Scans Table QR
    QR->>PoS: Identifies Table & Session
    PoS->>Cust: Serves Self-Order UI
    Cust->>PoS: Places Order (pos.order)
```

Sources: [addons/pos_self_order/__manifest__.py:2-5](addons/pos_self_order/__manifest__.py#L2-L5), [addons/pos_self_order/__manifest__.py:75-80](addons/pos_self_order/__manifest__.py#L75-L80)

## Sales and Product Integration

The PoS frontend shares many components with the standard Sales and eCommerce modules to ensure consistency in product configuration and pricing.

### Shared Sales Assets
The `web.assets_backend` bundle for PoS includes utilities from the Sales module:
*  `sale.combo_configurator_dialog`: Manages selection of products in a bundle.
*  `sale.product_configurator_dialog`: Handles product attributes and variants.
*  `sale.quantity_buttons`: Standardized UI elements for modifying line quantities.

Sources: [addons/sale/__manifest__.py:52-65](addons/sale/__manifest__.py#L52-L65), [addons/website_sale/__manifest__.py:155-165](addons/website_sale/__manifest__.py#L155-L165)

## Development and Testing

Testing for the PoS frontend is split between unit tests and browser-based tours.

### Test Bundles
*  **Unit Tests**: Assets are loaded via `web.assets_unit_tests`, including mock servers and specialized helpers.
*  **Tours**: Located in `static/tests/pos/tours`, these verify end-to-end flows like opening a session, adding products, and processing payments.
*  **Hoot Tests**: Used for testing interactions in the web framework.

Sources: [addons/point_of_sale/__manifest__.py:136-160](addons/point_of_sale/__manifest__.py#L136-L160), [skills/odoo-web-guidelines/SKILL.md:15](skills/odoo-web-guidelines/SKILL.md#L15)

### Critical Path: App Boot
The application initializes through `point_of_sale/static/src/app/main.js`. This file is excluded from unit test bundles because tests manually mount the application to the DOM for better isolation.

Sources: [addons/point_of_sale/__manifest__.py:228-230](addons/point_of_sale/__manifest__.py#L228-L230)
