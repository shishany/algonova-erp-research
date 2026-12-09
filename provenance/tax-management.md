# Tax management (VAT and withholding) — provenance

The research record behind `algonova-erp/docs/design/modules/tax-management.md`.

## Sources read

- **Triosuite:** `LedgerTaxCodes`, `LedgerTaxGroups`, `LedgerTaxGroupCodes`, `LedgerTaxAuthorities`, `LedgerTaxAuthorityDetails`, `LedgerTaxPeriodYears`, `LedgerTaxPeriodYearDetails`, `LedgerTaxTransactions`, `LedgerTaxTransactionsReportTemplates`, `LedgerTaxSettlement`, `LedgerTaxSettlementDetails`, `LedgerTaxReferenceTypes`.
- **SAP S/4HANA:** `reference/sap/localisation.md` and `finance.md` (tax reporting, advance return, tax determination); the Saudi localisation notes.
- **ERP4:** nothing recorded.
- **Algonova repos:** the Tracker is before VAT; VAT returns are prepared in the current books today (business-process.md M3). gym-platform VAT receipts. Tax code determination is already specified in `tax-codes.md`.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (VT-01 to VT-10).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Tax register built from document lines | LedgerTaxTransactions | Tax reporting items | — | **Adopt** | Every posted line writes a register row with code, rate, base, tax, direction, tax date |
| Filing periods from a filing profile | LedgerTaxPeriodYears | Tax return periods | — | **Adopt** | Monthly or quarterly from the dated filing profile; status open, prepared, filed, paid |
| VAT return working paper | LedgerTaxTransactionsReportTemplates | Advance return report | — | **Improve** | Return boxes are dated configuration; each box drills to its register rows; adjustments carry reasons |
| Settlement of the tax account | LedgerTaxSettlement | Tax clearing | — | **Adopt** | Settlement entry moves output and input tax to the payable or refundable account; payment goes through payables |
| Input tax recovery and partial exemption | — | Proportional deduction | — | **New (flagged)** | Recovery factor per period as dated data; real estate cases await the tax adviser |
| Reverse charge and imports | Tax group handling | Reverse charge | — | **Adapt** | Determined by tax-codes.md; both sides appear in the return |
| Withholding tax | Tax groups on payments | Withholding tax reporting | — | **Adapt** | Rate by payment type and residence; certificate and monthly report |
| Tax authority as supplier | LedgerTaxAuthorities | — | — | **Adopt** | Payment of tax through payables to the authority party |
| Corrections after filing | — | — | — | **New** | A filed period is never reopened; corrections go to the next return as adjustments |
| Tax date rule | — | — | — | **New** | Supply date, else invoice date; stored on the line |

*10 capabilities.*
