---
title: "Sales and CRM"
wiki_page_id: "pg-sales-and-crm"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/sale/\_\_manifest\_\_.py](addons/sale/__manifest__.py)
- [addons/crm/\_\_manifest\_\_.py](addons/crm/__manifest__.py)
- [addons/sale/README.md](addons/sale/README.md)
- [addons/sale_management/\_\_manifest\_\_.py](addons/sale_management/__manifest__.py)
- [odoo/addons/base/data/ir_module_module.xml](odoo/addons/base/data/ir_module_module.xml)
- [addons/website_sale_slides/data/sale_order_demo.xml](addons/website_sale_slides/data/sale_order_demo.xml)
</details>

# Sales and CRM

The Sales and CRM systems manage the complete customer lifecycle from initial contact to final invoicing. The CRM module tracks leads and opportunities, while the Sales module handles quotations, sales orders, and the transition to billing. These modules integrate with marketing, accounting, and warehouse management to centralize customer interactions and financial data.

Sources: [addons/sale/README.md:1-12](addons/sale/README.md#L1-L12), [addons/crm/__manifest__.py:6-8](addons/crm/__manifest__.py#L6-L8)

## System Architecture

The architecture relies on a modular structure where `sale` provides the core machinery, `crm` handles the lead pipeline, and `sale_management` extends these with advanced UI features like dashboards and reports.

### Module Dependencies
The following diagram illustrates the primary dependencies for the Sales and CRM ecosystem.

```mermaid
graph TD
    subgraph Core
        BASE[base_setup]
        UTM[utm]
    end

    subgraph CRM_System
        CRM[crm]
        PHONE[phone_validation]
    end

    subgraph Sales_System
        SALE[sale]
        SALE_MGMT[sale_management]
        TEAM[sales_team]
    end

    CRM --> BASE
    CRM --> TEAM
    CRM --> UTM
    CRM --> PHONE
    SALE --> TEAM
    SALE --> UTM
    SALE_MGMT --> SALE
```

The CRM module depends on `sales_team` and `utm` for tracking, while the Sales module builds upon `sales_team` and integrates with `account_payment` for financial processing.
Sources: [addons/sale/__manifest__.py:11-15](addons/sale/__manifest__.py#L11-L15), [addons/crm/__manifest__.py:12-23](addons/crm/__manifest__.py#L12-L23), [addons/sale_management/__manifest__.py:31](addons/sale_management/__manifest__.py#L31)

## CRM Workflow and Lead Management

The CRM module manages the sales funnel by converting leads into opportunities. It uses stages to track progress and supports automated lead prediction and merging.

### Feature Summary
| Component | Description |
| --- | --- |
| Leads/Opportunities | Tracks prospects and converts them into actionable sales opportunities. |
| Stages | Defines the pipeline progression (e.g., New, Qualified, Won). |
| Lost Reasons | Categorizes why opportunities failed to close. |
| Recurring Plans | Manages subscription-based revenue models. |

Sources: [addons/crm/__manifest__.py:27-37](addons/crm/__manifest__.py#L27-L37), [addons/sale/README.md:85-88](addons/sale/README.md#L85-L88)

### Sales Pipeline Flow
The following flowchart shows the progression from a lead to a confirmed sale.

```mermaid
flowchart TD
    Lead[Lead Created] --> Qualify[Qualify Opportunity]
    Qualify --> Quote[Create Quotation]
    Quote --> Negotiation[Negotiate Terms]
    Negotiation --> Confirm[Confirm Sales Order]
    Confirm --> Invoice[Generate Invoice]
    
    Negotiation -.-> Lost[Mark as Lost]
    Lost --> Reason[Assign Lost Reason]
```

Opportunities convert to quotations in one click, transitioning the data from the CRM context into the Sales order processing system.
Sources: [addons/sale/README.md:89-91](addons/sale/README.md#L89-L91), [addons/sale_management/__manifest__.py:14-16](addons/sale_management/__manifest__.py#L14-L16)

## Sales Order Processing

The Sales module automates the transition from professional PDF quotations to confirmed orders and invoices. It supports multiple invoicing methods, including time and materials, delivery orders, or fixed prices.

### Core Data Models
| Model | Description |
| --- | --- |
| `sale.order` | The primary document for quotations and confirmed orders. |
| `sale.order.line` | Individual items, products, or services within an order. |
| `sales_team` | Organizational units for managing groups of salespersons. |
| `sale.report` | Consolidated views for sales performance analysis. |

Sources: [addons/sale/__manifest__.py:33-47](addons/sale/__manifest__.py#L33-L47), [addons/website_sale_slides/data/sale_order_demo.xml:7-14](addons/website_sale_slides/data/sale_order_demo.xml#L7-L14)

### Quotation to Invoice Sequence
This sequence diagram demonstrates the interaction between a salesperson and the system during order confirmation.

```mermaid
sequenceDiagram
    participant S as Salesperson
    participant SO as Sale Order System
    participant INV as Invoicing Module
    participant P as Partner/Portal

    S->>SO: Create Quotation
    SO->>P: Send via Email/Portal
    P->>SO: Accept/Sign Quotation
    SO->>SO: action_confirm()
    SO->>INV: sale_make_invoice_advance
    INV-->>S: Draft Invoice Created
```

Sources: [addons/sale/README.md:14-22](addons/sale/README.md#L14-L22), [addons/sale/__manifest__.py:30-31](addons/sale/__manifest__.py#L30-L31), [addons/website_sale_slides/data/sale_order_demo.xml:60-64](addons/website_sale_slides/data/sale_order_demo.xml#L60-L64)

## Sales Management and Performance

The `sale_management` module provides tools for sales managers to track objectives and historical data. It includes a dashboard for monitoring monthly turnover and personal quotations.

### Management Tools
*  **SO Templates:** Standardize order creation with predefined product sets.
*  **Monthly Turnover Graph:** Visual representation of revenue trends.
*  **Digest Emails:** Periodic summaries of sales performance for the team.

Sources: [addons/sale_management/__manifest__.py:22-29](addons/sale_management/__manifest__.py#L22-L29), [addons/sale_management/__manifest__.py:33-40](addons/sale_management/__manifest__.py#L33-L40)

## Integration and Extensibility

The system integrates with various Odoo apps to expand functionality:
*  **Warehouse:** Manages stock availability across different warehouses and shipping methods (partial or at once).
*  **Accounting:** Automatically generates recurring invoices and tracks payment terms.
*  **Website/eCommerce:** Shares the same internal machinery for online sales and portal access.
*  **UTM:** Tracks the origin of leads and sales campaigns.

Sources: [addons/sale/__manifest__.py:7-9](addons/sale/__manifest__.py#L7-L9), [addons/sale/README.md:27-33](addons/sale/README.md#L27-L33), [addons/sale_management/__manifest__.py:18-25](addons/sale_management/__manifest__.py#L18-L25)

## Conclusion

The Sales and CRM ecosystem provides a unified platform for managing customer relationships and revenue generation. By integrating lead tracking with flexible order processing and automated invoicing, the system reduces data entry and allows sales teams to focus on conversion and long-term contract management.

Sources: [addons/sale/README.md:4-12](addons/sale/README.md#L4-L12), [addons/sale_management/__manifest__.py:11-16](addons/sale_management/__manifest__.py#L11-L16)
