# Commission — provenance

The research record behind `algonova-erp/docs/design/modules/commission.md`.

## Sources read

- **Algonova repos (main source):** AlgonovaTracker (`master` at `edd4148`). Migrations: `20261110000001_sales_commission.sql` (`commission_settings` with `deduction_pct` 20; `salespeople` with `rate_pct` 5 or 10; `client_referrals` one per client; `commission_statements` Draft / Paid / Cancelled with period and payment reference; `commission_lines` with base, deduction and rate snapshots, Earned / In statement / Paid / Reversed; `job_commission_sync` trigger), `20261111000001_workstream_engine.sql` (`directory_referrals`: one referring salesperson per client for all workstreams, kept in step with CA), `20261112000001_engine_work.sql` (commission per payment; reversal of a payment reverses its commission unless already in a statement; statements per currency over CA and engine), `20261116000001_sales_role.sql`, `20261116000002_sales_access.sql` (sales sign-in linked one-to-one to a salesperson; reads only through `sales_clients()`, `sales_jobs()`, `sales_commission()`, `sales_statements()`, `sales_me()`), `20261114000001_finance.sql` (re-charged fees and markup earn no commission). `docs/ROADMAP.md` (vision; "Commission rules (confirmed by the owner, 6 Nov 2026)"; Phases 1, 2A, 2B, 7A).
- **Triosuite:** `reference/triosuite/modules/sales.md`: `SalesCommissionGroups` (calculation type, range type, ledger accounts, apply invoice returns, grace period, previous periods), `SalesCommissionRanges` (by target amount or quantity, per customer group or customer), `SalesCommissionDayRanges` (percentage by days to collect), `SalesCommissionPositions` (share by position, equal share), `SalesCommisionConditions` (SQL condition), `SalesCommisionProposals` with transactions, distributions and status, posted to a ledger voucher; `SalesCommissionNonPaid`. Also commission fields on CRM opportunities (broker, percentage).
- **SAP S/4HANA:** `reference/sap/sales-and-billing.md` (Settle Sales Commissions, Analyze Detailed Statement Sales Commissions, condition contracts with settlement calendars for commissions and rebates).
- **Executive Intelligence:** `crm_sales_target` (targets per person and period) noted for phase 08.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (CN-01 to CN-13).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Referral: one salesperson per client, every service, no end date | — (per salesman on documents) | Partner function on documents | One referring salesperson per client for all workstreams (Tracker 2A) | **Adopt (Algonova)** | Referral is a dated record per client and company; changing it applies to payments after the change |
| Rate belongs to the salesperson | Rate by group, range, position | Condition records | 5% or 10% per salesperson (Tracker) | **Adopt + improve** | Dated rate per salesperson, any value from the plan's allowed list, approved |
| Fixed deduction before the rate | — | — | 20% deduction setting (Tracker) | **Adopt + improve** | Dated configuration with source and approval, not a single settings row |
| Earned on payment, partial payments partial | Collected amount in proposals | Settlement on billing | Earned per payment before VAT (Tracker 2B) | **Adopt (Algonova)** | Same; the base is the paid service amount before VAT, in the payment currency |
| Snapshot of base, deduction and rate | Proposal lines | Settlement documents | Snapshots on each line (Tracker) | **Adopt** | |
| Fees and markups excluded | — | — | No commission on re-charged fees or markup (Tracker 4) | **Adopt** | Excluded by line kind, not by a flag typed by users |
| Reversal follows the payment | Invoice returns | Cancellation | Payment reversal reverses commission unless in a statement (Tracker 2B) | **Improve** | Already-settled commission is clawed back as a negative line in the next statement |
| Payout statements per salesperson and currency | Proposals with status, posted | Settlement runs | Draft → Paid statements, weekly or monthly, per currency (Tracker) | **Adopt (Algonova)** | Statement approval through workflow; payment through finance from phase 05 |
| Salesperson self-service | — | — | Sales sign-in with own clients, jobs, commission only (Tracker 7A) | **Adopt (Algonova)** | Portal user on the salesperson's party with the *Party* scope |
| Commission plans (ranges, tiers, day ranges, positions) | Groups, ranges, day ranges, positions | Condition technique | — | **Adapt (later)** | A plan record holds the method; phase 04 ships the referral method only; tiers come when a plan needs them |
| Conditions as SQL | SQL condition queries | — | — | **Leave** | No SQL in configuration (workflow engine rule) |
| Posting commission expense and accrual | Ledger accounts on groups | Accruals | — | **Adapt (phase 05)** | Posting profiles in finance; phase 04 records statements only |
| Sales targets | — | — | `crm_sales_target` (EI) | **Leave (to phase 08)** | KPI engine and targets in phase 08 |

*13 capabilities: adopted 9, adapted 2, left out 2 (SQL conditions, targets to phase 08).*

## Mapping from earlier systems (for phase 04 migration)

| Earlier record | Algonova record |
| --- | --- |
| Tracker `salespeople` | Person party with *partner* role (freelance) or *employee* role, `is_salesperson`, by `parties.md`; rate → `commission.salesperson_rate` (valid from the person's creation date) |
| Tracker `commission_settings.deduction_pct` | Dated configuration *commission deduction* (20%, valid from 6 Nov 2026, source: owner decision) |
| Tracker `directory_referrals` / `client_referrals` | `commission.referral` (valid from `referred_on`) |
| Tracker `commission_lines` | `commission.line` with original snapshots and status |
| Tracker `commission_statements` | `commission.statement` with status and payment reference |
| Tracker sales sign-ins (`salespeople.user_id`) | Portal user linked to the salesperson's party (re-invited; passwords are never moved) |
