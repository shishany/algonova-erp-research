# Budgets and budget control — provenance

The research record behind `algonova-erp/docs/design/modules/budgets.md`.

## Sources read

- **Triosuite:** `Budget`, `BudgetDetails`, `BudgetPerDimension`, `BudgetPerLedger`, `BudgetTransactions`, `BudgetTransPeriods`, `BudgetControlTypes`, `BudgetControlLayerTypes`, `BudgetAllocationTypes`, `BudgetLedgerSourceTypes`, `BudgetStatus`; `LedgerParameter.ActivateBudgetControl`.
- **SAP S/4HANA:** `reference/sap/finance.md`: Cost Center Budget Report, Commitments by Cost Center, financial plan data copy and compress.
- **ERP4:** nothing recorded.
- **Algonova repos:** executive-intelligence `fin_budget`; Tracker per-workstream finance views; budget rate versions in `currencies-and-rates.md`.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (BU-01 to BU-08).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Budget by account and dimension per period | Budget details, per dimension | Financial plan data | EI fin_budget | **Adopt + improve** | One budget line table: account, cost centre, business line, project, period |
| Versions and revisions | BudgetStatus | Plan versions | — | **Adapt** | Original, revised and forecast versions; revision through workflow; compare any two |
| Budget control levels | Control types and layers | Availability control | — | **Adopt** | Modes none, warn, block per account class; evaluated at approval |
| Control on commitments | — | Commitments by cost centre | — | **Adopt + improve** | Approved bills, approved expenses and later purchase orders count as commitments |
| Budget rates | — | Plan currency | rate_budget_version | **Adopt** | Budget converted at the version's rates |
| Phasing and allocation | Allocation types | Distribution | — | **Adapt** | Even, seasonal or custom percentages |
| Actual versus budget | BudgetRpt | Budget report | Tracker finance views | **Adopt** | Variance with drill to the ledger; cards on the workspace |
| Copy and roll forward | — | Copy plan data | — | **Adopt** | Copy a version with an uplift percentage |

*8 capabilities.*
