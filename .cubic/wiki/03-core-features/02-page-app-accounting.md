---
title: "Accounting and Invoicing"
wiki_page_id: "page-app-accounting"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/account/\_\_manifest\_\_.py](addons/account/__manifest__.py)
- [addons/account/models/account_move_send.py](addons/account/models/account_move_send.py)
- [addons/account/populate/populate_demo.xml](addons/account/populate/populate_demo.xml)
- [addons/account_edi_ubl_cii/models/account_edi_xml_ubl_bis3.py](addons/account_edi_ubl_cii/models/account_edi_xml_ubl_bis3.py)
- [addons/l10n_pl_edi/data/fa3_template.xml](addons/l10n_pl_edi/data/fa3_template.xml)
- [addons/l10n_my_edi/models/account_edi_xml_ubl_my.py](addons/l10n_my_edi/models/account_edi_xml_ubl_my.py)
</details>

# Accounting and Invoicing

The Accounting and Invoicing system provides a simplified method for tracking financial transactions, managing vendor bills, and issuing customer invoices. It integrates payment registration and follow-up processes without requiring complex accounting entries from the user.

The system automates the generation of legal documents, including PDF reports and Electronic Data Interchange (EDI) files, while maintaining structural integrity through journals, account tags, and tax configurations.

Sources: [addons/account/\_\_manifest\_\_.py:8-14](addons/account/\_\_manifest\_\_.py#L8-L14), [addons/account/models/account_move_send.py:16-20](addons/account/models/account_move_send.py#L16-L20)

## Core Data Models

The system organizes financial data through several interconnected models that define the chart of accounts, tax structures, and transaction records.

### Transactional Components
The primary record for any financial transaction is the `account.move`, which represents journal entries, customer invoices, and vendor bills. Each move contains multiple `account.move.line` records that detail the debits, credits, and product information.

### Structural Components
*  **account.account**: Defines the specific ledger accounts (e.g., assets, liabilities, income, expenses).
*  **account.journal**: Categorizes transactions into specific logs such as Sales, Purchase, Cash, or Bank.
*  **account.tax**: Manages tax calculations (percent, fixed, or division) and their applicability to sales or purchases.
*  **account.payment.term**: Defines the schedule for when payments are due relative to the invoice date.

Sources: [addons/account/populate/populate_demo.xml:51-140](addons/account/populate/populate_demo.xml#L51-L140), [addons/account/populate/populate_demo.xml:193-210](addons/account/populate/populate_demo.xml#L193-L210)

| Component | Description |
| :--- | :--- |
| `account.move` | The central model for all entries; handles `out_invoice`, `in_invoice`, and `entry` types. |
| `account.journal` | Grouping mechanism for entries; supports `sale`, `purchase`, `cash`, `bank`, and `general`. |
| `account.tax` | Calculation engine for VAT and other levies; linked to `account.tax.group`. |
| `account.analytic.plan` | Framework for multi-dimensional accounting and cost center tracking. |

Sources: [addons/account/populate/populate_demo.xml:83-108](addons/account/populate/populate_demo.xml#L83-L108), [addons/account/populate/populate_demo.xml:273-280](addons/account/populate/populate_demo.xml#L273-L280)

## Invoice Sending and Document Generation

The system utilizes an abstract class, `account.move.send`, to manage the logic for delivering invoices to partners via multiple channels.

### Sending Workflow
The workflow identifies the appropriate sending method (email, EDI, or post) based on partner configurations. It generates a PDF report and applies necessary electronic formats before delivery.

```mermaid
flowchart TD
    Start[Start Send Process] --> CheckState[Check Move State: Must be 'posted']
    CheckState --> GetSettings[Load Default Settings]
    GetSettings --> GeneratePDF[Generate PDF Report]
    GeneratePDF --> ElectronicExport[Generate EDI/XML Files]
    ElectronicExport --> AttachDoc[Link Documents to Move]
    AttachDoc --> Delivery{Sending Method?}
    Delivery -- Email --> SendMail[Post Message with Attachments]
    Delivery -- EDI --> WebService[Call EDI Web Service]
    SendMail --> Notification[Notify Author via Bus]
    WebService --> Notification
```

Sources: [addons/account/models/account_move_send.py:532-600](addons/account/models/account_move_send.py#L532-L600), [addons/account/models/account_move_send.py:168-190](addons/account/models/account_move_send.py#L168-L190)

### Error Handling and Fallback
If a legal document generation fails, the system provides an `allow_fallback_pdf` option. This generates a proforma PDF report instead of a legal invoice to allow the business process to continue while logging the error in the chatter.

Sources: [addons/account/models/account_move_send.py:507-520](addons/account/models/account_move_send.py#L507-L520)

## Electronic Data Interchange (EDI)

The system supports international standards for electronic invoicing, specifically Universal Business Language (UBL) and Cross Industry Invoice (CII).

### UBL BIS Billing 3.0
The `account.edi.xml.ubl_bis3` model implements the Peppol BIS 3.0 standard. It maps Odoo data fields to standardized XML nodes, including:
*  **Supplier/Customer Party**: Identification numbers and addresses.
*  **Monetary Totals**: Net, tax, and gross amounts.
*  **Tax Total**: Breakdown of taxes by category code.

Sources: [addons/account_edi_ubl_cii/models/account_edi_xml_ubl_bis3.py:16-40](addons/account_edi_ubl_cii/models/account_edi_xml_ubl_bis3.py#L16-L40), [addons/account_edi_ubl_cii/models/account_edi_xml_ubl_bis3.py:110-140](addons/account_edi_ubl_cii/models/account_edi_xml_ubl_bis3.py#L110-L140)

### Regional Implementations
Specific localizations extend the base UBL logic to comply with national regulations:
*  **Poland (KSeF)**: Uses the `FA(3)` XML format, mapping Odoo tax tags (e.g., K_19, K_17) to specific boxes in the Polish JPK_V7 declaration.
*  **Malaysia (MyInvois)**: Requires specific identification types like TIN (Tax Identification Number) and BRN (Business Registration Number). It also enforces UTC timestamps for document issuance.

Sources: [addons/l10n_pl_edi/data/fa3_template.xml:13-60](addons/l10n_pl_edi/data/fa3_template.xml#L13-L60), [addons/l10n_my_edi/models/account_edi_xml_ubl_my.py:192-230](addons/l10n_my_edi/models/account_edi_xml_ubl_my.py#L192-L230)

### EDI Data Mapping Schema

```mermaid
classDiagram
    class AccountMove {
        +String name
        +Date invoice_date
        +Float amount_total
    }
    class EDIDocument {
        +AccountingSupplierParty
        +AccountingCustomerParty
        +TaxTotal
        +LegalMonetaryTotal
    }
    class UBL_BIS3 {
        +export_invoice()
    }
    class MyInvois_MY {
        +TIN_Validation()
        +UTC_Timestamp()
    }
    AccountMove --> EDIDocument : Transforms
    EDIDocument <|-- UBL_BIS3 : Implements
    UBL_BIS3 <|-- MyInvois_MY : Specializes
```

Sources: [addons/account_edi_ubl_cii/models/account_edi_xml_ubl_bis3.py:16-25](addons/account_edi_ubl_cii/models/account_edi_xml_ubl_bis3.py#L16-L25), [addons/l10n_my_edi/models/account_edi_xml_ubl_my.py:68-100](addons/l10n_my_edi/models/account_edi_xml_ubl_my.py#L68-L100)

## Payment Integration and Reconciliation

The system manages the lifecycle of a payment from registration to reconciliation against invoices.

### Prepayments and Deposits
In specific localizations like Malaysia, a reconciled payment is only recognized as a prepayment if the payment date is strictly before the invoice date. The system calculates the `total_paid_amount` by summing these advance payments to determine the final `PayableAmount` in the invoice document.

Sources: [addons/l10n_my_edi/models/account_edi_xml_ubl_my.py:633-655](addons/l10n_my_edi/models/account_edi_xml_ubl_my.py#L633-L655)

### Bank Statement Processing
The `account.bank.statement.line` model automates the creation of bank statements. These lines are matched with existing payments or invoices using `account.reconcile.model`, which applies matching rules based on labels, amounts, or partner information.

Sources: [addons/account/populate/populate_demo.xml:249-270](addons/account/populate/populate_demo.xml#L249-L270)

## Summary
The Accounting and Invoicing system centralizes financial management by linking journal entries to automated document delivery and international EDI standards. It ensures compliance through regional localizations while maintaining a simplified interface for payment registration and reconciliation.
