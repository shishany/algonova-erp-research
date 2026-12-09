# General ledger — provenance

The research record behind `algonova-erp/docs/design/modules/general-ledger.md`.

## Sources read

- **Triosuite:** `reference/triosuite/modules/accounting.md`: `LedgerTable` (accounts), `LedgerTableTemplates`, `LedgerTypes`, `AccountLevels`, `AccountJournalNames` (19 rows), `AccountJournals`, `AccountJournalTrans`, `AccountJournalReverse`, `AccountJournalMulti`, `LedgerPeriods`, `LedgerPeriodYears`, `LedgerPeriodStatus`, `LedgerPeriodYearClosing`, `LedgerPostingLayers`, `CustPostingProfiles`, `VendPostingProfiles`, `FAPostingProfiles`, `Dimensions`, `LedgerDimensionsValidation`, `AccountAccruals`, `Currencies`, `CurrencyExchanges`, `LedgerParameter`.
- **SAP S/4HANA:** `reference/sap/finance.md` (journal entry apps, Automatic Account Determination, Balance Carryforward Status, accrual postings, Allocation Flow, Currency Exchange Rates; the universal journal idea of one line table carrying all dimensions).
- **ERP4:** no code read; nothing recorded.
- **Algonova repos:** executive-intelligence migrations `20261117000600_finance.sql` (`fin_account`, `fin_journal_entry`, `fin_journal_line`, balance check trigger, `fin.seed_chart_of_accounts`) and `20261117000800_posting_rules.sql` (`fin_account_map`, `fin.post_source`, `fin.reverse_source`, `fin.recognise_revenue`); `fin_revenue_recognition`; gym-platform revenue runs. AlgonovaTracker `finance_ledger` read model.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (GL-01 to GL-12).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Chart of accounts per company from a template | LedgerTable with levels, types, templates | G/L account master with chart of accounts, account groups | EI fin_account + seed_chart_of_accounts | **Adopt + improve** | Algonova template chart with account types and a mapped group chart; statutory mapping per country is dated data |
| Journals (voucher types) with numbering | 19 journal names, each with number series and status | Journal entry types | — | **Adapt** | Journal types are value rows; one number series each (numbering.md); the type decides allowed sources |
| Posting profiles / account determination | Cust, Vend, FA posting profiles with detail rows | Automatic Account Determination | EI fin_account_map by purpose and business unit | **Improve** | One determination table: event, party group, product category, business line, tax code to accounts; dated; tested with a preview |
| Single line table with all dimensions on each line | Journal lines plus separate dimension tables and allocation | Universal journal: every line carries all dimensions | EI journal line has business unit and project | **Adopt (SAP) + improve** | Dimension columns on every ledger line (branch, cost centre, business line, project, party, product, employee, asset); no separate dimension tables |
| Balanced entries only; posted entries never edited | Journal status; reverse journal table | Reversal, no edit after posting | EI check_entry_balance trigger | **Adopt** | Database trigger checks balance; reversal creates a mirror entry linked to the original |
| Posting inside the source command | Procedures post from document screens | Posting at document release | EI fin.post_source on source change | **Improve** | Source and posting are one transaction; failure blocks the source; idempotent on (source type, id, version) |
| Periods per module with open and closed states | LedgerPeriods and status per type | Posting periods per account type | EI period sign-off | **Adapt** | Open, soft-closed (finance only) and closed per module; sign-off checklist feeds statements |
| Year-end closing and opening balances | LedgerPeriodYearClosing, opening and closing journal names | Balance carryforward | — | **Adapt** | Closing run creates a closing entry and carries balances; reopen by reversal only |
| Recurring, accrual and allocation journals | AccountAccruals with dimension sources | Accrual postings, allocation cycles | — | **Adapt** | One journal template with schedule and percentage allocations by dimension |
| Multi-currency lines and revaluation | Currencies, CurrencyExchanges; revaluation in journals | Foreign currency valuation | — | **Adapt** | Line keeps transaction amount, currency, rate and base amount; realised gain at settlement; revaluation run at period end, reversed on the first day of the next period |
| Revenue and expense deferrals | — | Accrual and deferral engine | EI fin_revenue_recognition, gym revenue runs | **Adopt (Algonova) + improve** | Deferral schedule on a document line; monthly run posts the release; amendments by reversal |
| Manual journal with approval | Journal approval workflow | Journal entry release workflow | — | **Adapt** | Workflow scenario by amount, account class and period state; attachment required |

*12 capabilities.*

## Mapping from earlier systems (for the phase 05 migration)

| Earlier record | Algonova record |
| --- | --- |
| Zoho Books chart of accounts (Algonova) | `ledger.account` per company, mapped to group accounts |
| Zoho Books opening balances | Opening balance journal per company at the cut-over date |
| Tracker `finance_ledger` | Not migrated; reports read the new ledger from the cut-over date |
