---
title: "Accounting and Invoicing"
wiki_page_id: "pg-accounting-invoicing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/account/\_\_manifest\_\_.py](addons/account/__manifest__.py)
- [addons/account/populate/populate\_demo.xml](addons/account/populate/populate_demo.xml)
- [addons/account/models/account\_move\_send.py](addons/account/models/account_move_send.py)
- [addons/account\_edi\_ubl\_cii/models/account\_edi\_xml\_ubl\_bis3.py](addons/account_edi_ubl_cii/models/account_edi_xml_ubl_bis3.py)
- [addons/l10n\_pl\_edi/data/fa3\_template.xml](addons/l10n_pl_edi/data/fa3_template.xml)
- [addons/l10n\_my\_edi/models/account\_edi\_xml\_ubl\_my.py](addons/l10n_my_edi/models/account_edi_xml_ubl_my.py)
</details>

# Accounting and Invoicing

The Accounting and Invoicing system manages financial transactions, vendor follow-ups, and customer billing. It provides automated methods for registering payments and keeping books without requiring manual entry of complete account abstracts.

Sources: [addons/account/\_\_manifest\_\_.py:7-14](addons/account/\_\_manifest\_\_.py#L7-L14)

## Core Accounting Components

The system structures financial data through journals, accounts, and tax configurations. It uses a chart of accounts to categorize assets, liabilities, equity, income, and expenses.

### Financial Structure Elements

| Component | Description |
| :--- | :--- |
| **account.account** | Defines the ledger accounts (e.g., receivable, payable, income, expense). |
| **account.journal** | Categorizes transactions into Sale, Purchase, Cash, Bank, or General types. |
| **account.tax** | Manages VAT and other tax calculations with percent, fixed, or division types. |
| **account.payment.term** | Defines the due dates and conditions for payments. |

Sources: [addons/account/populate/populate\_demo.xml:65-110](addons/account/populate/populate\_demo.xml#L65-L110)

### Transaction Flow
The following flowchart illustrates the high-level data flow from transaction creation to financial reporting.

```mermaid
flowchart TD
    A[Partner/Product Data] --> B[Journal Entry / account.move]
    B --> C{Move Type}
    C -->|out_invoice| D[Customer Invoice]
    C -->|in_invoice| E[Vendor Bill]
    C -->|entry| F[Misc Entry]
    D & E --> G[Tax Calculation]
    G --> H[Post Move]
    H --> I[Payment Registration]
    I --> J[Reconciliation]
```

The system generates `account.move` records based on partner and product data, calculates taxes, and requires posting before reconciliation with payments.
Sources: [addons/account/populate/populate\_demo.xml:135-260](addons/account/populate/populate\_demo.xml#L135-L260)

## Invoicing and Electronic Data Interchange (EDI)

The invoicing system supports electronic document generation and distribution through standard formats like UBL (Universal Business Language) and CII (Cross Industry Invoice).

### Document Export and Sending
The `account.move.send` model provides shared functions for sending invoices via email or EDI. It handles PDF report generation and manages dynamic attachments.

*  **Sending Methods**: Determines if an invoice is sent via email, post, or EDI based on partner settings.
*  **Validation**: Checks if moves are "posted" before allowing document generation.
*  **Fallback**: Generates proforma PDF reports if standard legal document generation fails.

Sources: [addons/account/models/account\_move\_send.py:20-80](addons/account/models/account\_move\_send.py#L20-L80), [addons/account/models/account\_move\_send.py:348-360](addons/account/models/account\_move\_send.py#L348-L360)

### Electronic Invoicing Formats
Odoo implements localized EDI standards by inheriting from base UBL 2.1 templates.

```mermaid
classDiagram
    class AccountEdiXmlUBL21 {
        <<Abstract>>
    }
    class AccountEdiXmlUBLBIS3 {
        _export_invoice_filename()
        _add_invoice_monetary_total_nodes()
    }
    class AccountEdiXmlUBLMyInvoisMY {
        _get_myinvois_document_node()
        _add_myinvois_document_tax_grouping()
    }
    AccountEdiXmlUBL21 <|-- AccountEdiXmlUBLBIS3
    AccountEdiXmlUBL21 <|-- AccountEdiXmlUBLMyInvoisMY
```

Specific implementations for regions like Norway (BIS3) or Malaysia (MyInvois) override base UBL logic to include local tax identifiers and currency requirements.
Sources: [addons/account\_edi\_ubl\_cii/models/account\_edi\_xml\_ubl\_bis3.py:15-30](addons/account\_edi\_ubl\_cii/models/account\_edi\_xml\_ubl\_bis3.py#L15-L30), [addons/l10n\_my\_edi/models/account\_edi\_xml\_ubl\_my.py:44-60](addons/l10n\_my\_edi/models/account\_edi\_xml\_ubl\_my.py#L44-L60)

## Localized Compliance

The system utilizes QWeb templates and XML structures to comply with regional tax authority requirements.

### Polish KSeF (FA-3)
The Polish localization generates e-invoices in the FA(3) XML format.
*  **Entity Identification**: Maps Odoo seller/buyer data to `Podmiot1` and `Podmiot2` nodes, cleaning VAT numbers of prefixes.
*  **Tax Summaries**: Aggregates net and tax amounts using JPK\_V7 tags (e.g., K\_19 for 23% VAT).
*  **Currency Conversion**: Converts tax amounts to PLN (field `P_14_xW`) for foreign currency invoices.

Sources: [addons/l10n\_pl\_edi/data/fa3\_template.xml:25-100](addons/l10n\_pl\_edi/data/fa3\_template.xml#L25-L100), [addons/l10n\_pl\_edi/data/fa3\_template.xml:135-160](addons/l10n\_pl\_edi/data/fa3\_template.xml#L135-L160)

### Malaysian MyInvois
The Malaysian implementation requires specific identification types (TIN, BRN, NRIC) and formatted phone numbers.
*  **Self-Billing**: Inverts the supplier and customer roles when the document type code is between 11 and 14.
*  **Consolidated Invoices**: Uses a specific generic TIN (`EI00000000010`) for general public transactions.

Sources: [addons/l10n\_my\_edi/models/account\_edi\_xml\_ubl\_my.py:100-140](addons/l10n\_my\_edi/models/account\_edi\_xml\_ubl\_my.py#L100-L140), [addons/l10n\_my\_edi/models/account\_edi\_xml\_ubl\_my.py:220-250](addons/l10n\_my\_edi/models/account\_edi\_xml\_ubl\_my.py#L220-L250)

## Reconciliation and Payments

Reconciliation links payments to invoices or bank statement lines to balance accounts.

1.  **Bank Statements**: `account.bank.statement.line` records represent actual cash flows.
2.  **Reconciliation Models**: Use triggers (manual/auto) and label matching (contains/regex) to automate the linking process.
3.  **Payment State**: Invoices transition from `not_paid` to `partial` or `paid` once reconciled.

Sources: [addons/account/populate/populate\_demo.xml:270-305](addons/account/populate/populate\_demo.xml#L270-L305), [addons/l10n\_pl\_edi/data/fa3\_template.xml:305-330](addons/l10n\_pl\_edi/data/fa3\_template.xml#L305-L330)

## Summary
The Accounting and Invoicing module provides a robust framework for managing financial records and ensuring global compliance. By utilizing a modular architecture for EDI and localized tax templates, Odoo handles complex regional requirements while maintaining a unified core for journal management and payment reconciliation.
