---
title: "Inventory and Manufacturing"
wiki_page_id: "pg-inventory-manufacturing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/mrp/__manifest__.py](addons/mrp/__manifest__.py)
- [addons/stock/__manifest__.py](addons/stock/__manifest__.py)
- [addons/mrp/data/mrp_data.xml](addons/mrp/data/mrp_data.xml)
- [addons/stock/populate/populate_demo.xml](addons/stock/populate/populate_demo.xml)
- [addons/mrp_account/data/mrp_account_demo.xml](addons/mrp_account/data/mrp_account_demo.xml)
- [addons/mrp_subcontracting/__manifest__.py](addons/mrp_subcontracting/__manifest__.py)
</details>

# Inventory and Manufacturing

Inventory and Manufacturing systems manage the lifecycle of products from raw material storage to finished goods production. The Inventory module tracks stock levels, locations, and movements. The Manufacturing module (MRP) handles production orders, bills of materials, and work center operations.

These systems integrate to automate replenishment and ensure material availability for production. The Inventory system provides the logistical framework. The Manufacturing system uses this framework to consume components and produce new items.
Sources: [addons/stock/__manifest__.py:1-5](addons/stock/__manifest__.py#L1-L5), [addons/mrp/__manifest__.py:1-8](addons/mrp/__manifest__.py#L1-L8)

## Inventory Management Architecture

The inventory system organizes products within a hierarchical structure of warehouses and locations. It uses stock quants to represent the real-time quantity of a specific product at a specific location.

### Warehouse and Location Structure
Warehouses contain multiple locations, such as internal, view, or supplier locations. Internal locations represent physical shelves or zones where stock is stored and counted.
Sources: [addons/stock/populate/populate_demo.xml:39-65](addons/stock/populate/populate_demo.xml#L39-L65)

```mermaid
graph TD
    WH[Warehouse] --> ZoneA[Zone A: View]
    WH --> ZoneB[Zone B: View]
    ZoneA --> Shelf1[Row-01-Shelf-01: Internal]
    ZoneA --> Shelf2[Row-01-Shelf-02: Internal]
    ZoneB --> Shelf3[Row-02-Shelf-01: Internal]
```

The diagram above shows the parent-child relationship between warehouses, zones, and individual storage shelves.
Sources: [addons/stock/populate/populate_demo.xml:48-65](addons/stock/populate/populate_demo.xml#L48-L65)

### Stock Movements
Stock movements record the transfer of products between locations. Every transaction consists of a source location and a destination location.

| Movement Type | Source Usage | Destination Usage | Description |
| :--- | :--- | :--- | :--- |
| Receipt | Supplier | Internal | Incoming goods from vendors. |
| Delivery | Internal | Customer | Outgoing goods to clients. |
| Internal Transfer | Internal | Internal | Movement within the warehouse. |
| Manufacturing | Source Location | Production | Components moved to production. |
Sources: [addons/stock/populate/populate_demo.xml:79-114](addons/stock/populate/populate_demo.xml#L79-L114), [addons/mrp_account/data/mrp_account_demo.xml:6-12](addons/mrp_account/data/mrp_account_demo.xml#L6-L12)

## Manufacturing Operations

The Manufacturing module manages production through Manufacturing Orders (MO) and Bills of Materials (BoM). It coordinates the consumption of components to create finished products.

### Manufacturing Order Lifecycle
A manufacturing order progresses through several states to track production progress. It links to inventory moves to reserve and consume materials.
Sources: [addons/mrp_account/data/mrp_account_demo.xml:27-56](addons/mrp_account/data/mrp_account_demo.xml#L27-L56)

```mermaid
flowchart TD
    Draft[Draft MO] --> Confirm[Action Confirm]
    Confirm --> Assign[Action Assign Items]
    Assign --> Producing[Qty Producing]
    Producing --> Post[Post Inventory]
    Post --> Done[Mark Done]
```

The flowchart illustrates the standard sequence of functions called to complete a production order.
Sources: [addons/mrp_account/data/mrp_account_demo.xml:27-56](addons/mrp_account/data/mrp_account_demo.xml#L27-L56)

### Bill of Materials (BoM)
The Bill of Materials defines the components required to manufacture a product. It serves as the template for every Manufacturing Order.
Sources: [addons/mrp/__manifest__.py:8](addons/mrp/__manifest__.py#L8), [addons/mrp_account/data/mrp_account_demo.xml:11](addons/mrp_account/data/mrp_account_demo.xml#L11)

## Work Center Productivity

Manufacturing involves resources called Work Centers. System configuration defines how these centers operate and why they might stop.

### Productivity Loss Categories
The system tracks why Work Centers are not productive using specific loss types.
- **Availability**: Material shortages or equipment failure.
- **Performance**: Reduced operating speeds.
- **Quality**: Process defects or reduced yield.
- **Productive**: Active time spent on manufacturing tasks.
Sources: [addons/mrp/data/mrp_data.xml:25-45](addons/mrp/data/mrp_data.xml#L25-L45)

### Resource Calendars
Work centers follow resource calendars to define available capacity. A standard configuration might specify 40 hours per week with 8-hour daily shifts.
Sources: [addons/mrp/data/mrp_data.xml:74-88](addons/mrp/data/mrp_data.xml#L74-L88)

## Integrated Replenishment

Reordering rules (orderpoints) automate inventory replenishment. These rules trigger when stock levels fall below a defined minimum quantity.

| Field | Description |
| :--- | :--- |
| `product_min_qty` | The threshold that triggers a new order. |
| `product_max_qty` | The target quantity to reach after replenishment. |
| `trigger` | Can be 'auto' (automatic) or 'manual'. |
Sources: [addons/stock/populate/populate_demo.xml:135-144](addons/stock/populate/populate_demo.xml#L135-L144)

## Accounting and Subcontracting

Manufacturing cost structures integrate with analytic accounting. The system computes product costs based on BoM components and work center operations. Subcontracting allows external vendors to perform production steps while maintaining inventory traceability.
Sources: [addons/mrp_account/__manifest__.py:11-20](addons/mrp_account/__manifest__.py#L11-L20), [addons/mrp_subcontracting/__manifest__.py:1-5](addons/mrp_subcontracting/__manifest__.py#L1-L5)

### Tracking and Traceability
The system supports lot and serial number tracking. This enables full traceability from the component receipt to the finished product delivery.
Sources: [addons/stock/populate/populate_demo.xml:69-77](addons/stock/populate/populate_demo.xml#L69-L77), [addons/mrp_account/data/mrp_account_demo.xml:33](addons/mrp_account/data/mrp_account_demo.xml#L33)

## Summary

Inventory and Manufacturing systems provide a unified workflow for supply chain management. Inventory defines the locations and stock levels. Manufacturing defines the recipes and production steps. Together, they ensure that materials move efficiently through the production lifecycle while maintaining accurate costs and traceability.
