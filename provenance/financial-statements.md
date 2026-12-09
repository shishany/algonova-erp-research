# Financial statements and period close — provenance

The research record behind `algonova-erp/docs/design/modules/financial-statements.md`.

## Sources read

- **Triosuite:** `LedgerFinancialStatementReportDefinitions`, `...DefinitionRows`, `...DefinitionColumns`, `...RowTypes`, `CashFlowCategoryTypes`, `AccountBalanceRpt`, `AccountStatementRpt`, `LedgerProfitAndLossTempDetails`, `LedgerPeriodYearClosing`.
- **SAP S/4HANA:** `reference/sap/finance.md`: Balance Sheet/Income Statement (`FAC_FINANCIAL_STATEMENT_SRV`), Audit Journal, period close monitors.
- **ERP4:** nothing recorded.
- **Algonova repos:** executive-intelligence print statements and finance KPIs on demo data; period sign-off (`reporting-and-kpis.md`).

## Where each part came from

The full rows are in `../harvest-matrix.csv` (FS-01 to FS-08).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Statement definitions as data (rows, columns, formulas) | Definitions with rows, columns and row types | Financial statement versions | EI print statements | **Adopt + improve** | Definition rows reference group accounts; formulas; a company can add rows through a change set |
| Trial balance with drill | AccountBalanceRpt | Trial balance | — | **Adopt** | By company, period range, dimension; opens the entries |
| Profit and loss and balance sheet with comparatives | Definitions | Income statement, balance sheet | — | **Adopt** | Prior period, prior year and budget columns |
| Cash flow statement | CashFlowCategoryTypes | Cash flow statement | — | **Adapt** | Indirect method; each account carries a cash flow category |
| Notes and schedules | — | Notes to financial statements | — | **Adapt** | Schedules (assets, receivables aging, tax) attach to the pack |
| Account statements and general ledger report | AccountStatementRpt | G/L line items | — | **Adopt** | By account, party, dimension |
| Month-end close checklist and sign-off | — | Close monitor | Period sign-off | **Improve** | Ordered checklist with blockers from live checks |
| Statement pack in two languages, with a group version | — | — | — | **New** | Pack per company and for the group; both languages; export |

*8 capabilities.*
