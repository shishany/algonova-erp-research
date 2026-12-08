# Agreements and renewals — provenance

The research record behind `algonova-erp/docs/design/modules/agreements-and-renewals.md`.

## Sources read

- **Algonova repos (main source):** AlgonovaTracker (`master` at `edd4148`). Migrations: `20261018000001_client_onboarding.sql` (`legal_terms`, `terms_acceptances`, onboarding `agreements`: contract and NDA issued, signed copy, staff approval), `20261102000001_text_agreements.sql` (`service_agreements`: Draft / Active / Ended, approved on, expires on, reminder 45 days and price notice 30 days before expiry as generated columns, terms text, rates as JSON, received flags for NDA, CR, VAT, national address and bank details; `agreement_mail` queue), `20261102000002_agreement_mail_cron.sql` (daily queue at 09:00 Riyadh, hourly delivery, 5 tries, claim and retry), `20261102000003_agreement_scope.sql` (requests limited to services on the active agreement), `20261102000004_agreement_service_lock.sql` (dates, services and prices locked after first save; corrections by the super admin only, with field history; activation writes client prices valid to the day before expiry), `20261111000001_workstream_engine.sql` (`ws_agreements` with contracting company and currency; `ws_agreement_lines` with service, quantity, agreed unit price, billing type One-time / Monthly / Annual, start, end or renewal date, auto-renew flag; Expired when all dated lines ended; lines ended, never deleted), `20261113000001_renewals.sql` (`renewal_register` view over both agreement kinds; `renewal_actions` Renewed / Not renewing (reason) / Snooze (until) / Reopen; `ws_renewal_mail` one row per line and renewal date; `workstreams.renewal_email` and `renewal_notice_days` default 45), `20261114000001_finance.sql` (expected income from renewals: contract value for annual lines, monthly amounts until the end, last 12 months billed as reference for CA). `docs/agreement-register.md`, `docs/ROADMAP.md` (vision "renewals everywhere", Phases 2A, 3, 4, 18A starts-on).
- **Triosuite:** `reference/triosuite/modules/subscription.md` (`SubscriptionContract*`: contract types, statuses, BOQ, discounts, contract wizard from quotations, activation, additions, cancellations with reasons), `service.md` (`ServiceContracts`, `ServiceContractDetails`, `ServiceContractStatus`), `sales.md` (consignment agreements; insurance product agreements).
- **SAP S/4HANA:** `reference/sap/sales-and-billing.md` (Manage Sales Contracts: header, items, validity, partner functions, pricing elements; contract fulfilment rates; condition contracts with settlement calendars). `docs/sap-process-models.md` (contract-to-renewal pattern).
- **Others:** gym-platform memberships (freeze, transfer, cancel window) noted for phase 09 subscriptions; not used here.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (AG-01 to AG-14).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| One agreement model for every line of business | Separate subscription, service and consignment contracts | Contract types | Two models: CA text agreements and engine agreements (Tracker) | **Improve** | One agreement with typed lines; the old two models merge |
| Contracting company and currency | Company per contract | Sales organisation | Any Algonova company, currency from it (Tracker 2A) | **Adopt (Algonova)** | Company is the RLS company; currency per agreement, prices exact decimals |
| Lines with billing pattern | BOQ lines | Items with billing plan | One-time / Monthly / Annual lines with start and end (Tracker) | **Adopt + extend** | Billing pattern comes from the service (`products-and-services.md`); quarterly and half-yearly added |
| Agreed prices become client prices | — | Pricing in the contract | Activation writes client prices to the day before expiry (Tracker) | **Adopt (Algonova)** | Through `price.set_customer_prices`; price lines carry the agreement as source |
| Lock after approval, corrections with history | Status-driven | Change documents | Fill-once after first save, super-admin corrections with field history (Tracker) | **Improve** | Approved terms are never edited: an amendment is a new version through approval; corrections of typing errors on drafts only |
| Required documents before activation | — | — | Received flags for NDA, CR, VAT, address, bank (Tracker) | **Improve** | Collaboration checklist with attachments, configurable per agreement type |
| Start date in the future | Start date | Validity | Starts on may be future (Tracker 18A) | **Adopt** | In force only from the start date |
| Request scope from the agreement | — | Contract release orders | Requests only for services on the active agreement (Tracker) | **Adopt (Algonova)** | A setting per business line (decision in `requests-and-jobs.md`) |
| Renewal register across all agreements | — | — | One register over both kinds, views overdue / 45 / 90 days (Tracker 3) | **Adopt (Algonova)** | One register of terms ending, from one agreement model |
| Renewal outcomes | Cancellation with reasons | — | Renewed, Not renewing (reason), Snooze, Reopen, kept in history (Tracker) | **Adopt + improve** | Renewed creates the next term with its own lines (no expiry moved on an approved record) |
| Reminder before renewal | — | — | 45 days, per workstream mailbox, queue, retries, no duplicates (Tracker) | **Adopt (Algonova)** | Through the notifications service; notice days per business line as dated configuration |
| Price notice before renewal | — | — | 30 days price notice column (Tracker) | **Adopt** | Notice-deadline date shown and used by the reminder text |
| Expected income from agreements | — | Contract fulfilment | Annual value, monthly per month, CA last-12-months reference (Tracker 4) | **Adapt** | A query for finance and dashboards; contract values apart from estimates |
| Subscription billing (invoices on schedule), proration, membership freezes | Subscription billing and additions | Billing plans | Tracking only (Tracker); gym memberships | **Leave (to phases 05 and 09)** | Invoices from schedules come with invoicing (05); memberships with subscriptions (09) |

*14 capabilities: adopted 9, adapted 1, improved 3, left out 1 (scheduled invoices and memberships, to later phases).*

## Mapping from earlier systems (for phase 04 migration)

| Earlier record | Algonova record |
| --- | --- |
| Tracker `service_agreements` (Conformity Advisory) | `agreements.agreement` (business line *conformity advisory*, company Algonova Saudi Arabia, SAR) + one term (approved on, starts on, expires on) + lines from `rates` (service, unit price) |
| Tracker received flags | Checklist lines with state *received* (no file; note "received before migration") |
| Tracker `ws_agreements` + `ws_agreement_lines` | Agreement + term per distinct period + lines (billing type → billing pattern; `end_on` → term end) |
| Tracker `renewal_actions` | `agreements.renewal_action` with original dates |
| Tracker `agreement_mail`, `ws_renewal_mail` (sent rows) | Notification history (read-only); pending rows are recomputed, not copied |
| Tracker client prices sourced from agreements | Customer price lines with the migrated agreement as source (`products-and-services.md` §9) |
| Tracker onboarding `agreements`, `terms_acceptances` | Agreement documents in collaboration (attachments as links), terms acceptance kept on the agreement history |
