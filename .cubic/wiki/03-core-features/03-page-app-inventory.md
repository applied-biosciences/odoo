---
title: "Inventory and Manufacturing (MRP)"
wiki_page_id: "page-app-inventory"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/mrp/models/mrp_bom.py](addons/mrp/models/mrp_bom.py)
- [addons/mrp/data/mrp_data.xml](addons/mrp/data/mrp_data.xml)
- [addons/mrp/data/mrp_demo.xml](addons/mrp/data/mrp_demo.xml)
- [addons/mrp_account/__manifest__.py](addons/mrp_account/__manifest__.py)
- [addons/mrp/static/src/components/mo_overview/mrp_mo_overview.xml](addons/mrp/static/src/components/mo_overview/mrp_mo_overview.xml)
- [addons/mrp_account/data/mrp_account_demo.xml](addons/mrp_account/data/mrp_account_demo.xml)
- [addons/mrp/__manifest__.py](addons/mrp/__manifest__.py)
</details>

# Inventory and Manufacturing (MRP)

The Inventory and Manufacturing (MRP) system manages the lifecycle of production orders, assembly structures, and manufacturing resources. It integrates product definitions, supply chain logistics, and financial tracking to coordinate complex production workflows.

The system uses Bills of Materials (BoM) to define product components and workcenter operations. Manufacturing Orders (MO) track the actual transformation of raw materials into finished goods while updating inventory levels and production costs.

## Bill of Materials (BoM)

The Bill of Material (`mrp.bom`) defines the quantity of components needed to manufacture a product. It supports multiple structures, including standard manufacturing and kit-based assemblies.

### BoM Types
The system supports two primary BoM types:
1.  **Manufacture this product**: Creates a manufacturing order for the finished product.
2.  **Kit (Phantom)**: Splits the product into its components during a stock move (e.g., Sales Order delivery) without requiring a manufacturing order.

Sources: [addons/mrp/models/mrp_bom.py:34-40](addons/mrp/models/mrp_bom.py#L34-L40)

### Key Data Structures

| Field | Description |
| :--- | :--- |
| `product_tmpl_id` | The product template defined by the BoM. |
| `type` | Specifies if the BoM is a standard manufacture or a kit. |
| `bom_line_ids` | List of components and their required quantities. |
| `byproduct_ids` | Products produced alongside the main product. |
| `operation_ids` | Routing steps required at specific workcenters. |
| `ready_to_produce` | Condition for starting production (All available or ASAP). |

Sources: [addons/mrp/models/mrp_bom.py:42-100](addons/mrp/models/mrp_bom.py#L42-L100)

### BoM Relationship Diagram
This diagram illustrates the hierarchical relationship between a Bill of Materials, its lines, and associated operations.

```mermaid
classDiagram
    class MrpBom {
        +Char code
        +Selection type
        +Float product_qty
        +Many2one product_tmpl_id
        +One2many bom_line_ids
        +One2many operation_ids
    }
    class MrpBomLine {
        +Many2one product_id
        +Float product_qty
        +Many2one operation_id
        +Many2one child_bom_id
    }
    class MrpRoutingWorkcenter {
        +Char name
        +Many2one workcenter_id
        +Float time_cycle
    }
    MrpBom "1" --* "many" MrpBomLine : contains
    MrpBom "1" --* "many" MrpRoutingWorkcenter : defines routing
    MrpBomLine "0..1" --> MrpBom : explodes into
```

Sources: [addons/mrp/models/mrp_bom.py:16-25](addons/mrp/models/mrp_bom.py#L16-L25), [addons/mrp/models/mrp_bom.py:590-630](addons/mrp/models/mrp_bom.py#L590-L630)

## Manufacturing Operations

Manufacturing Orders (MO) execute the instructions defined in the BoM. The system tracks consumption of raw materials and registration of finished goods.

### BoM Explosion Logic
When a manufacturing process starts, the system "explodes" the BoM to identify all recursive components. If a component has its own BoM of type `phantom`, the system replaces that component with its own sub-components.

Sources: [addons/mrp/models/mrp_bom.py:410-455](addons/mrp/models/mrp_bom.py#L410-L455)

### Production Workflow
1.  **Confirmation**: You confirm the MO, which reserves raw materials.
2.  **Assignment**: The system assigns available stock from the source location.
3.  **Consumption**: You record the quantities of components consumed.
4.  **Mark Done**: You complete the production, which increases finished goods stock and decreases raw material stock.

Sources: [addons/mrp_account/data/mrp_account_demo.xml:21-65](addons/mrp_account/data/mrp_account_demo.xml#L21-L65)

```mermaid
flowchart TD
    Start[Create MO] --> Confirm[Action Confirm]
    Confirm --> CheckStock{Material Available?}
    CheckStock -- No --> Replenish[Replenishment Rule]
    CheckStock -- Yes --> Assign[Action Assign]
    Assign --> Produce[Qty Producing]
    Produce --> Post[Post Inventory]
    Post --> Done[Button Mark Done]
```

Sources: [addons/mrp_account/data/mrp_account_demo.xml:21-50](addons/mrp_account/data/mrp_account_demo.xml#L21-L50), [addons/mrp/models/mrp_bom.py:465-480](addons/mrp/models/mrp_bom.py#L465-L480)

## Workcenter Productivity

Workcenters represent the physical locations or machines where operations occur. The system tracks efficiency through Overall Equipment Effectiveness (OEE).

### Productivity Loss Categories
The system tracks downtime and efficiency losses using the following types:
*  **Availability**: Material availability, equipment failure, or setup adjustments.
*  **Performance**: Reduced speed during operation.
*  **Quality**: Process defects or reduced yield.
*  **Productive**: Time spent actively producing goods.

Sources: [addons/mrp/data/mrp_data.xml:28-75](addons/mrp/data/mrp_data.xml#L28-L75)

## Cost Accounting

The `mrp_account` module calculates the total cost of finished goods. It aggregates the cost of components and workcenter operations.

### Cost Calculation Factors
1.  **Component Cost**: Valuation of raw materials consumed.
2.  **Operation Cost**: Calculated based on workcenter hourly rates and operation duration.
3.  **Cost Share**: Byproducts can be assigned a percentage of the total production cost.

Sources: [addons/mrp_account/__manifest__.py:12-20](addons/mrp_account/__manifest__.py#L12-L20), [addons/mrp/models/mrp_bom.py:808-815](addons/mrp/models/mrp_bom.py#L808-L815)

### MO Overview UI
The system provides a visual overview of production costs and statuses.

| Component | Description |
| :--- | :--- |
| **Status** | Shows if components are reserved or need replenishment. |
| **Unit Cost** | The planned or actual cost per unit produced. |
| **Cost Breakdown** | List showing average costs for components vs. operations. |

Sources: [addons/mrp/static/src/components/mo_overview/mrp_mo_overview.xml:24-100](addons/mrp/static/src/components/mo_overview/mrp_mo_overview.xml#L24-L100)

## Summary

The Inventory and Manufacturing system provides a robust framework for managing production. It ensures inventory accuracy by linking stock moves directly to manufacturing activities. By combining recursive BoM structures with detailed workcenter productivity tracking, the system offers precise control over production timelines and product costing. Significant features like phantom BoMs for kits and byproduct cost-sharing allow for flexible manufacturing strategies across different industries.
