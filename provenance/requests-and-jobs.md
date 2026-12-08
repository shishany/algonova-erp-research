# Requests and jobs — provenance

The research record behind `algonova-erp/docs/design/modules/requests-and-jobs.md`.

## Sources read

- **Algonova repos (main source):** AlgonovaTracker (`master` at `edd4148`). Migrations: `20261017000001_init.sql` (`client_requests` Submitted / In review / Accepted / Declined / Cancelled; CA `jobs` with stages Preparing, Waiting for client, Submitted on Saber, With CB, Issued, Rejected, Cancelled; `job_notes`, `job_documents`, `tasks`, `client_prices`, `field_history`, `change_requests`), `20261101000003_request_jobs.sql` (`request_lines` with quantity, agreed unit price, decision, owner, due date, prerequisite, number of jobs; conversion to jobs idempotent; split divides the fee, remainder to the last job; line and job fee locked once jobs exist; `job_dependencies` without cycles; generic statuses Not started / In progress / Waiting / Completed; outcome separate from progress), `20261101000004_job_time.sql` (`job_time_runs`, `job_time_entries`: job timer), `20261112000001_engine_work.sql` (`ws_requests`, `ws_request_lines`, `ws_jobs`, `ws_job_billing` and `ws_project_values` kept apart from job rows for finance RLS, `ws_payments` partial, never above the job amount, reversed with a reason; `ws_tasks`), `20261114000001_finance.sql` (`finance_ledger`, `finance_expected`, `expenses` with re-charge and 10% markup from `finance_settings`), `20261204000001_ca_daily_work.sql` (saved views, waiting on CB alert, `status_changed_at`), `20261214000001_cancelled_jobs.sql` (cancelled jobs leave totals), `20261215000001_job_sheet_import.sql` (job sheet import: preview, apply, re-upload, one job per group, log), `20261216000001_slim_job_forms.sql`, `20261218000001_free_services.sql` (zero-price services for every client), `20261117000001_client_portals.sql` (portal requests). `docs/request-workflow.md`, `docs/ROADMAP.md` (Phases 2B, 4, 6, 7B, 16D, 18F, 19).
- **Triosuite:** `reference/triosuite/modules/projects.md` (project tasks, task statuses, resources and timesheets), `service.md` (service orders and check-lists, service closing and invoice), `general.md` (request types).
- **SAP S/4HANA:** `reference/sap/service.md` (service orders and items, service confirmations), `reference/sap/projects.md` (work packages, time confirmations). `docs/sap-process-models.md` (request-to-service pattern).
- **Executive Intelligence:** `prj_*` tables (projects, milestones, assignments) noted for phase 08; not used here.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (JB-01 to JB-16).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Client request with service lines | Request types | Service request with items | Request with lines, from staff or portal (Tracker) | **Adopt (Algonova)** | One request model for every business line; channel recorded |
| Line decisions (accept, decline, pending) | — | Item status | Per-line decision by admins (Tracker 2B) | **Adopt (Algonova)** | Decision through a command with the decision right; request status computed from lines |
| Price from agreement or price list | Price list | Pricing procedure | Client price, else standard; confirmed at review (Tracker) | **Adopt + improve** | Price determination (`products-and-services.md`); each line stores the price line used |
| Conversion to jobs, split with exact fee | — | Service order from request | Idempotent conversion, split fee, remainder to last (Tracker) | **Adopt (Algonova)** | Same, exact decimals in the request currency |
| Lock scope and fee once jobs exist | — | — | Line scope and fee locked (Tracker) | **Adopt** | Extra scope is a new line; a fee change is a reversal plus a new line |
| Prerequisites between jobs | Task dependencies | Network relationships | Prerequisite in the same request, no cycles, split prerequisites (Tracker) | **Adopt (Algonova)** | Dependency check as a database rule |
| Generic job statuses with outcome apart | Task statuses | User and system status | Not started, In progress, Waiting, Completed, Cancelled; outcome separate (Tracker) | **Adopt + extend** | Business lines may add sub-stages mapped to the generic statuses |
| Owner, next action, deadline, progress | Task owner | Responsible | Same fields (Tracker) | **Adopt** | |
| Cancelled jobs leave totals | — | — | Line counts agreed total minus cancelled jobs (Tracker 18F) | **Adopt** | Computed, nothing stored |
| Job timer and time entries | Timesheets | Time confirmations | Job timer runs and entries (Tracker) | **Adopt** | Time entries on jobs; HR timesheets (phase 07) read them |
| Job sheet import | — | Mass upload | Excel job sheet with preview, apply, re-upload, log (Tracker 19A) | **Adapt** | On the integration service's upload pattern; the conformity edition supplies its sheet |
| Billing and payments per job (interim) | Service invoices | Billing from service orders | Billed / paid tracking, payments reversed with a reason (Tracker 2B, 4) | **Adapt** | Interim billing record until invoicing (phase 05); finance-only fields |
| Re-charged fees with markup | — | — | Expense flagged re-charge, fee + 10% markup income, no commission (Tracker 4) | **Adapt** | Pass-through fee lines on the job; markup percentage as dated configuration |
| Waiting alerts and digests | Notifications | — | Owner digest after 3 days, escalation after 7; waiting on CB alert (Tracker 16B, 16D) | **Adopt + improve** | Days as dated configuration; sent by notifications |
| Saved views (my jobs, waiting) | — | Worklists | Saved views (Tracker 16D) | **Adopt** | Screen engine saved views |
| Projects, milestones, health, boards | Projects | Projects | Project management (Tracker 12B) | **Leave (to phase 08)** | Projects module; phase 04 links jobs to the light project record only |

*16 capabilities: adopted 12 (three of them extended or improved), adapted 3, left out 1 (project management to phase 08).*

## Mapping from earlier systems (for phase 04 migration)

| Earlier record | Algonova record |
| --- | --- |
| Tracker `client_requests` + `request_lines` (CA) | `work.request` + `work.request_line` (business line *conformity advisory*) |
| Tracker `ws_requests` + `ws_request_lines` | `work.request` + lines (business line from the workstream) |
| Tracker CA `jobs` | `work.job` with the conformity sub-stage; CA-specific fields to `conformity.job_detail` (see `conformity-advisory.md`) |
| Tracker `ws_jobs` | `work.job` |
| Tracker `job_dependencies` | `work.job_dependency` |
| Tracker `job_time_runs`, `job_time_entries` | `work.time_entry` |
| Tracker `tasks`, `ws_tasks` on jobs | Core tasks linked to the job |
| Tracker `ws_job_billing`, CA invoice and paid fields | `work.job_billing` (interim) |
| Tracker `ws_payments`, CA paid marks | `work.job_receipt` (interim), reversals kept |
| Tracker `expenses` with re-charge | `work.job_recharge` for fees re-charged to clients; other expenses wait for finance (phase 05) |
| Tracker `job_sheet_imports` | Import job history (integration service) |
