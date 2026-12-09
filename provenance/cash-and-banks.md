# Cash, banks, cheques and guarantees — provenance

The research record behind `algonova-erp/docs/design/modules/cash-and-banks.md`.

## Sources read

- **Triosuite:** `BankTable`, `BankNames`, `BankGroups`, `BankTypes`, `BankReconciliation`, `BankReconciliationTrans`, `BankDeposits`, `BankDepositCheques`, `CashTransfer`, `CashBooks`, `BankChequeBooks`, `BankChequeBookDetails`, `CashReceiptCheques`, `CashGuaranteeDocuments`, `CashGuaranteeDocumentTypes`, `CashGuaranteeDocumentEncash`, `BankFacilityTypes`, `CashFlowCategories`, `B2BBanks`, `B2BPayments`.
- **SAP S/4HANA:** `reference/sap/finance.md` and `treasury.md`: Bank Statement Monitor, Bank Relationship Overview, Cash Flow Analyzer, Check Cash Flow Items, Define Bank Account Settings, Bank Account Applications and Changes.
- **ERP4:** nothing recorded.
- **Algonova repos:** executive-intelligence `fin_cash_forecast`; Tracker `finance_expected`; business-process.md M3.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (BK-01 to BK-10).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Bank and cash accounts | BankTable, CashBooks | House bank accounts | — | **Adopt** | Each bank account is a ledger account of its own; IBAN and bank in a restricted table |
| Transfers between accounts and companies | CashTransfer | Bank-to-bank transfer | — | **Adopt + improve** | A transfer is two linked lines; across companies it is an intercompany pair |
| Statement import | B2BBanks | Bank Statement Monitor | — | **Adapt** | File import (formats per bank, dated mappings); connector later (integration spec) |
| Reconciliation with matching rules | BankReconciliation and trans | Automatic bank statement reconciliation | — | **Adopt (SAP) + improve** | Rule order, suggestions with the reason, split and group matches, one-click accept |
| Deposits and cash in hand | BankDeposits, cash books | Cash journal | — | **Adopt** | Deposit slip groups receipts; cash count at close |
| Cheque books and post-dated cheques | BankChequeBooks, CashReceiptCheques | Check management | — | **Adopt + improve** | Cheques tracked by state; post-dated cheques sit off the ledger until their date and show in the forecast |
| Letters of guarantee | CashGuaranteeDocuments, encash | Guarantees | — | **Adopt** | Register with bank, amount, margin, expiry, renewal reminders; encashment posts |
| Cash position and forecast | — | Cash Flow Analyzer, liquidity forecast | EI fin_cash_forecast; Tracker finance_expected | **Improve** | Expected in and out from invoices, bills, expenses, cheques, payroll, legal renewals; 13 weeks, per currency |
| Bank facilities and loans | BankFacilityTypes | Bank relationship | — | **Leave (phase 09)** | Treasury and loans are catalogue #42 |
| Bank payment file | B2BPayments | Payment media | — | **Adapt** | File per bank format, approval before export |

*10 capabilities.*
