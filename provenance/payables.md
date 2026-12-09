# Payables, custody and claims — provenance

The research record behind `algonova-erp/docs/design/modules/payables.md`.

## Sources read

- **Triosuite:** `VendTable`, `VendInvoices`, `VendInvoiceTrans`, `VendCreditNotes`, `VendDebitNotes`, `VendPayments`, `VendPaymentTrans`, `VendPaymentMultiVend`, `VendSettlement*`, `CashPaymentRequests`, `CashPaymentOrders`, `B2BPayments`, `B2BSadadBills`, `CashCustodyTable`, `CashCustodyTransactions`, `CashCustodyOpening`, `CashCustodyAdjustment`, `CashExpenseClaim`, `CashExpenseTypes`.
- **SAP S/4HANA:** `reference/sap/finance.md`: Accounts Payable Overview, Approve Bank Payments, Create Payment Requisitions, Create Single Payment, Clear Outgoing Payments, supplier invoice apps, payment run.
- **ERP4:** nothing recorded.
- **Algonova repos:** executive-intelligence `fin_vendor_bill`, `fin_vendor_payment`, `fin_expense`; AlgonovaTracker expenses and re-charge (`pay_expense`, markup 10%); the interim records of `company-expenses.md`.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (AP-01 to AP-12).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Vendor bill with approval | VendInvoices with workflow | Supplier invoice with release | EI fin_vendor_bill | **Adopt + improve** | Bill from an attachment or a purchase order (phase 06); tax and dimensions on each line; approval by amount |
| Vendor credit and debit notes | VendCreditNotes, VendDebitNotes | Supplier credit memo | — | **Adopt** | Linked to the bill; reverses tax |
| Payment run | CashPaymentRequests then orders | Payment run and approve bank payments | — | **Adopt (SAP) + improve** | Select due bills, approve the run once, export a bank file, record the result at reconciliation |
| Single payment and advance to a supplier | VendPayments, advances | Create single payment | EI fin_vendor_payment | **Adopt** | An advance stays open and is allocated to bills later |
| Withholding tax on payment | LedgerTax tables | Withholding tax | — | **Adapt** | Rate from the tax-codes withholding rules; certificate printed with the payment |
| Supplier bank details change control | VendBankAccounts with status | Approve bank account changes | — | **Improve** | Two-person approval for changes; account numbers field-restricted and logged |
| Expense claims by employees | CashExpenseClaim and types | Expense reports | Tracker expenses | **Adapt** | Claim per employee with lines and receipts; an approved claim becomes a bill to the employee party |
| Custody and petty cash | CashCustodyTable, transactions, opening, adjustment | Petty cash | — | **Adopt + improve** | Custody account per employee; spend with proof; settlement to a claim; limit and count |
| Corporate cards | — | Card statements | — | **New** | Card statement import matched to claims; unmatched lines go to a worklist |
| Re-charge of fees to clients (+10%) | — | Cost re-billing | Tracker re-charge | **Adopt (Algonova)** | The re-charge stays one record on the job; the invoice line links it; the markup is dated configuration |
| Interim expenses handover | — | — | company-expenses.md interim records | **Adopt (Algonova)** | Open expenses become bills; schedules become recurring bill templates; paid ones stay as history |
| Aging and cash needs | Vendor aging | AP overview, days payable | — | **Adopt** | Aging and due-by-week feed the cash forecast |

*12 capabilities.*

## Mapping from earlier systems (for the phase 05 migration)

| Earlier record | Algonova record |
| --- | --- |
| Interim `expenses.expense` open | `ap.bill` with attachments, splits and dimensions |
| Interim `expenses.schedule` | Recurring bill template |
| Zoho Books open bills | Opening bills with original numbers |
