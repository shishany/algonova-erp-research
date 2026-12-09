# Company expenses — provenance

The research record behind `algonova-erp/docs/design/modules/company-expenses.md`.

## Sources read

- **Algonova repos (main source):** AlgonovaTracker (`master` at `edd4148`). Migration `20261114000001_finance.sql` (`finance_settings` with markup 10%; `expenses` with category Supplier / Subscription / Government / Legal renewal / Salary / freelance / Other, supplier, currency SAR / JOD / OMR, amount, due and paid dates, payment reference, recurring None / Monthly / Annual, re-charge fields; `save_expense`, `pay_expense` creating the next recurring occurrence once, `set_recharge_billing`; `finance_ledger` and `finance_expected` read models). `docs/ROADMAP.md` "Phase 4 decisions (6 Nov 2026)".
- **Triosuite:** `reference/triosuite/modules/cash-and-banks.md`: `CashExpenseClaim` (employee, custody, tax group, currency and rate, payment order, ledger voucher), `CashExpenseClaimTrans`, `CashExpenseTypes` (75 rows), `CashExpenseGroups`, `CashExpenseCategories`.
- **SAP S/4HANA:** `reference/sap/finance.md` (supplier invoice and payment apps, cash forecast, recurring documents, distribution of costs to account assignments).
- **ERP4:** nothing recorded. No ERP4 code was read.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (EX-01 to EX-08).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Expenses to pay | Claims, 75 expense types | Supplier invoice items | Expenses with category and workstream | **Adopt (Algonova) + improve** | Payee is a supplier party; dated categories; business line, cost centre, project, client |
| Recurring expenses | — | Recurring documents | Next created when the last is paid | **Improve** | Schedule creates occurrences ahead, paid or not |
| Expected expenses | — | Cash forecast | `finance_expected` | **Adopt (Algonova)** | Includes schedules and expected renewal costs; per currency |
| Approval | Claim workflow | Release strategies | Owner only | **Improve** | Workflow by amount; threshold starts at zero |
| Payment record | Payment orders | — | `pay_expense` | **Adopt + interim** | Replaced by payables in phase 05; interim read-only |
| Paid for a client | — | — | Re-charge with markup | **Adopt (Algonova)** | One record, on the job |
| Splits | Dimension rows | Distribution | One workstream tag | **Improve** | Percentage splits, defaults from department cost centres |
| Claims, petty cash, cards | Claims with custody | — | — | **Leave (phase 05)** | |

*8 capabilities: adopted 4, improved 3, left to phase 05 1.*

## Mapping from earlier systems (for phase 04 migration)

| Earlier record | Algonova record |
| --- | --- |
| Tracker `expenses` (not re-charge) | `expenses.expense`; category mapped to dated categories; supplier text to a supplier party |
| Tracker `expenses` with `recharge` | Re-charge line on the job (`requests-and-jobs.md`), shown here read-only |
| Recurring Monthly / Annual | `expenses.schedule` plus its occurrences |
| Workstream tag | Business line dimension |
