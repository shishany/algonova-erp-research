# Invoicing and receivables — provenance

The research record behind `algonova-erp/docs/design/modules/invoicing-and-receivables.md`.

## Sources read

- **Triosuite:** `CustTable`, `CustInvoices`, `CustInvoiceTrans`, `CustInvoiceReturns`, `CustCreditNotes`, `CustDebitNotes`, `CustReceipts`, `CustReceiptTrans`, `CustSettlement*`, `CustGroups`, `CustCollectors`, `CustBalanceConfirmationRpt`, `CustInstallmentTypes`, `AccountAgingPeriods`, `CustPostingProfiles`, `CustDiscountTypes`.
- **SAP S/4HANA:** `reference/sap/finance.md`: Accounts Receivable Overview, Clear Incoming Payments, Assign Open Items, Create Correspondence, Allowance for Doubtful Accounts; credit management and collections patterns (catalogue #162 and #163; `reference/sap/sales-and-billing.md`).
- **ERP4:** nothing recorded.
- **Algonova repos:** executive-intelligence `fin_invoice`, `fin_receipt`, `fin_receipt_allocation`, `fin.invoice_open_balance`, `check_allocations`, `check_credit_note`; AlgonovaTracker billed and paid per job with the oldest-first unpaid list and interim receipts; gym-platform VAT receipts; the ZATCA field list in ADR-0002.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (AR-01 to AR-12).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Customer invoice from order, job, agreement, subscription | CustInvoices from sales orders | Billing document from order or contract | EI fin_invoice; Tracker billed per job | **Adopt + improve** | Invoice created from a source through document flow; lines carry tax, dimensions and the source link |
| Credit and debit notes | CustCreditNotes, CustDebitNotes, returns | Credit and debit memos | EI check_credit_note | **Adopt** | Credit note references an invoice and cannot exceed its remaining credit; tax reversed |
| Receipts and allocation | CustReceipts with settlement tables | Clear incoming payments | EI receipt and allocations | **Adopt + improve** | One receipt, many invoices, oldest-first suggestion, partial allocation, advances kept unallocated |
| Receipt covering several customers | CustReceiptMultiCust | Manual clearing of several items | — | **Adapt** | Split one bank line over customers at reconciliation |
| Aging and statements | CustAgingRpt, balance confirmation | AR overview, aging analysis | Tracker oldest-first | **Adopt** | Aging buckets are dated configuration; statement and balance confirmation as prints |
| Dunning and reminders | — | Correspondence | — | **Improve** | Steps by days overdue and segment, sent through notifications; every reminder logged on the invoice |
| Credit limits and credit blocks | — | Credit management | — | **New** | Limit per customer and company; exposure from open items and orders; exceptions through workflow |
| Collections worklist, promises to pay, disputes | CustCollectors | Collections and dispute cases | — | **New** | Worklist by value and age; promise date; a dispute case blocks dunning and links to the invoice |
| Bad debt allowance and write-off | — | Allowance for doubtful accounts | — | **Adapt** | Allowance by aging rates (dated); write-off with approval and tax effect |
| E-invoice ready invoice fields | Not present | Not present | ADR-0002 field list | **New** | Invoice UUID, never-reset counter, type, supply date, tax lines stored from the first invoice |
| Interim billing handover from phase 04 | — | — | Tracker interim invoices and receipts | **Adopt (Algonova)** | Interim records become read-only history; open items move into invoices and receipts |
| Commission release on receipt | — | — | Tracker commission on receipt | **Adopt (Algonova)** | Receipt allocation publishes the event the commission module listens to |

*12 capabilities.*

## Mapping from earlier systems (for the phase 05 migration)

| Earlier record | Algonova record |
| --- | --- |
| Zoho Books open invoices | Opening invoices with original number, date, tax and balance |
| Tracker interim invoices and receipts | `ar.invoice` and `ar.receipt` marked source interim; read-only |
