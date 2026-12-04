---
title: "Sales and CRM"
wiki_page_id: "page-app-sales"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/sale/\_\_manifest\_\_.py](addons/sale/__manifest__.py)
- [addons/sale/README.md](addons/sale/README.md)
- [addons/crm/\_\_manifest\_\_.py](addons/crm/__manifest__.py)
- [addons/sale_management/\_\_manifest\_\_.py](addons/sale_management/__manifest__.py)
- [addons/website_sale_slides/data/sale_order_demo.xml](addons/website_sale_slides/data/sale_order_demo.xml)
</details>

# Sales and CRM

The Sales and CRM modules provide the internal machinery for managing the complete customer lifecycle, from initial lead acquisition to final invoicing. CRM tracks leads and opportunities through a pipeline, while the Sales module handles professional quotations and sales order management. These components integrate seamlessly to allow one-click conversion of opportunities into quotations, ensuring data consistency across the business workflow.

Sources: [addons/sale/README.md:3-8](addons/sale/README.md#L3-L8), [addons/crm/__manifest__.py:8-9](addons/crm/__manifest__.py#L8-L9)

## CRM Core Architecture

The CRM system tracks leads and closes opportunities using a pipeline-based approach. It relies on several supporting modules for communication (mail), scheduling (calendar), and marketing tracking (utm).

### Pipeline Components
The CRM module organizes sales efforts into several data models:
*  **Leads/Opportunities**: Records representing potential sales. Leads can be merged to remove duplicates.
*  **Stages**: Defined phases of the sales cycle (e.g., New, Qualified, Won).
*  **Lost Reasons**: Configurable categories to explain why an opportunity was not closed.
*  **Recurring Plans**: Structures for managing subscription-based or recurring revenue models.

Sources: [addons/crm/__manifest__.py:31-40](addons/crm/__manifest__.py#L31-L40), [addons/sale/README.md:73-77](addons/sale/README.md#L73-L77)

### CRM Data Flow
The following diagram illustrates how external interactions are captured and transformed within the CRM system.

```mermaid
flowchart TD
    A[Marketing Campaign] -->|UTM Tracking| B(Leads)
    C[Direct Contact] --> B
    B -->|Qualification| D{Opportunity}
    D -->|Lost| E[Lost Reason]
    D -->|Won| F[Sale Order]
    D -->|Activity| G[Calendar/Meeting]
```

The diagram shows the lifecycle of a lead from acquisition through marketing or direct contact to its eventual resolution as a won or lost opportunity.
Sources: [addons/crm/__manifest__.py:12-22](addons/crm/__manifest__.py#L12-L22), [addons/sale/README.md:73-77](addons/sale/README.md#L73-L77)

## Sales Management Workflow

The Sales module manages the internal machinery for Quotations, Sales Orders, and integration with eCommerce. It extends the basic CRM functionality into financial and logistical execution.

### The Sales Cycle
The standard workflow follows a specific progression:
1.  **Quotation**: Creating professional offers with specific pricing and terms.
2.  **Sales Order**: Confirming the quotation once the customer accepts.
3.  **Invoice**: Generating billing based on delivered products or fixed prices.

Sources: [addons/sale_management/__manifest__.py:12-16](addons/sale_management/__manifest__.py#L12-L16), [addons/sale/README.md:10-14](addons/sale/README.md#L10-L14)

### Key Sale Order Components
| Component | Purpose |
| :--- | :--- |
| **Pricelists** | Define specific prices for customer segments or special conditions. |
| **Sales Team** | Grouping sales representatives for performance tracking and gamification. |
| **Sale Order Lines** | Specific products or services included in an order with unit prices. |
| **UTM Campaign** | Tracks which marketing efforts resulted in the sale. |

Sources: [addons/sale/README.md:84-88](addons/sale/README.md#L84-L88), [addons/sale/__manifest__.py:10-14](addons/sale/__manifest__.py#L10-L14), [addons/website_sale_slides/data/sale_order_demo.xml:21-25](addons/website_sale_slides/data/sale_order_demo.xml#L21-L25)

### Order Confirmation Sequence
When an order is confirmed, the system transitions from a draft quotation to a binding sales order, triggering downstream activities such as delivery or invoicing.

```mermaid
sequenceDiagram
    participant User as Sales Representative
    participant SO as sale.order
    participant Act as mail.activity
    User->>SO: Create Quotation
    User->>SO: action_confirm()
    Note right of SO: Status changes to 'sale'
    SO->>Act: Generate follow-up activities
    Note over Act: e.g., 'Discuss discount'
```

This sequence shows the transition from quotation to a confirmed sale and the automated creation of activities.
Sources: [addons/website_sale_slides/data/sale_order_demo.xml:58-62](addons/website_sale_slides/data/sale_order_demo.xml#L58-L62), [addons/website_sale_slides/data/sale_order_demo.xml:46-56](addons/website_sale_slides/data/sale_order_demo.xml#L46-L56)

## Integration and Extensibility

The system is designed to be highly modular, allowing the activation of specific features based on business needs.

### Module Dependencies
The `sale` module acts as a core for several other functionalities:
*  **eCommerce**: Shared features for online and offline sales.
*  **Warehouse Management**: Integration for stock availability, partial deliveries, and shipping addresses.
*  **Account/Payment**: Integration for invoice generation and online payment portals.

Sources: [addons/sale/__manifest__.py:7-14](addons/sale/__manifest__.py#L7-L14), [addons/sale_management/__manifest__.py:18-24](addons/sale_management/__manifest__.py#L18-L24)

### Configuration Options
Users can personalize reports and workflows by activating specific modules:
*  **Subtotals/Categories**: Customizing the layout of sale order reports.
*  **Incoterms**: Managing international commercial terms for shipping.
*  **Analytics**: Integration with `account_analytic_line` for tracking profitability.

Sources: [addons/sale_management/__manifest__.py:27-30](addons/sale_management/__manifest__.py#L27-L30), [addons/sale/__manifest__.py:44-48](addons/sale/__manifest__.py#L44-L48)

## Summary
Sales and CRM provide a unified pipeline for lead management and revenue generation. By integrating marketing (UTM), communication (Mail), and financial execution (Invoicing), the system ensures that sales teams can focus on selling rather than data recording. The architecture supports significant scaling, from simple quotations to complex multi-warehouse shipping and recurring subscription management.

Sources: [addons/sale/README.md:16-18](addons/sale/README.md#L16-L18), [addons/sale/README.md:73-77](addons/sale/README.md#L73-L77)
