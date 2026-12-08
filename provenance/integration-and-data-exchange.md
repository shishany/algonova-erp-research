# Integration and data exchange — provenance

The research record behind `algonova-erp/docs/design/core/integration-and-data-exchange.md`.

## Sources read

- **Triosuite:** `reference/triosuite/modules/setting.md`: `SysAPIs` (435: a stored procedure exposed by name, SQL for parameters and returned data), `SysAPIParameters`, `SysAPIUsers` (444: security code, SSL required, allowed IP addresses, minimum delay between calls), `SysAPILogs` (caller, IP, parameters, result), `TrioAPIs` (656), `SysExternalAccounts` / `Parameters` (13 external accounts), `SysIntegrationTrans` / `Details` (branch-to-branch transfer runs with record counts and errors); `development.md`: `Sys_TableIntegrations` (branch-to-branch sync, both ways, every period), `DevImport` and nine `DevImport*` tables (customers, employees, vendors, products, users, subscriptions), `DevImportStatus`, `Sys_Batches` (scheduled jobs); `accounting.md` `AccountJournalTransImport`, `admin.md` `AdminSimInvoiceTransDetailsImport`.
- **SAP S/4HANA:** `reference/sap/technology-and-extensibility.md`: migrate your data and data migration status (validation messages), enterprise event enablement and business event logs, system outbound communication, message monitoring and the event error log, application job templates, application jobs, schedule pull integration job, import bank directories; `docs/sap-full-review.md` (the studied customer built uploaders for materials, budgets and activities and a local bank statement handler: every master and plan needs an upload template; Saudi bank formats must be configurable).
- **ERP4:** only what the architecture records (every function reachable through the API and events; an outbox; a typed SDK; MCP access for AI agents). No ERP4 code was read.
- **Algonova repos:** Executive Intelligence `20261127000100_integration.sql` (`int_source_system`, `int_field_mapping` with transforms `trim`, `date_format`, `lookup_by_code`, `lookup_by_external_id`, `map_value`; `int_import_job` with uploaded → validated → importing → completed; `int_import_error` with row, field and bilingual message; upsert on company, source and external id, one savepoint per row; dry run that rolls back; the `data_stale` alert); Tracker `scripts/import-*.ts` (Excel imports run by hand), `20261017000004_import_helpers.sql`, `pg_cron` jobs; NextComply `docs/ARCHITECTURE.md` (connector workers that poll connected systems and receive webhooks; connector catalogue with Saudi HR systems, e-signature and messaging).

## Where each part came from

The full rows are in `../harvest-matrix.csv` (IN-01 to IN-18).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Public API | Procedure exposed by name | Published APIs per object | Every function through the API | — | **Improve** | REST generated from the command and query registry, with an OpenAPI document and the typed SDK |
| API clients and keys | Security code, SSL, IP list, delay | Communication users and arrangements | — | — | **Adopt** | Keys per client (security spec) plus rate limits and quotas per key |
| API call log | API logs | Message monitoring | — | — | **Adopt** | Every call in the access log, with result and duration |
| Outbound events and webhooks | Web-service call on a notification | Event enablement, event logs | Outbox | — | **Adopt (outbox) + improve** | Signed webhooks, retries with back-off, dead letters, replay |
| Inbound webhooks | — | — | — | Connector workers receive webhooks (NextComply) | **Adopt** | Endpoint per connection; signature checked; raw message stored, then processed as a command |
| Connector framework | External accounts with parameters | Communication scenarios | — | Source systems (EI); connector workers (NextComply) | **Adapt** | Connector definition in code; company connection with secrets in the vault; mappings; schedule |
| Field mapping and transforms | — | Migration mapping | — | Mapping with five transforms (EI) | **Adopt (EI)** | Same transforms, plus value-list mapping and unit and currency checks |
| Import with dry run and error report | Import tables per object | Validation messages | — | Import job, errors, dry run, savepoint per row (EI) | **Adopt (EI) + improve** | Imports run as commands; rules and approvals apply; bilingual error file to download |
| Upload template for every master | Five import screens | Custom uploaders built by the customer | — | Excel scripts (Tracker) | **Improve** | Generated from the screen definition, with custom fields, bilingual headers and a value-list sheet |
| Migration from earlier systems | — | Migration cockpit and status | — | One-off scripts (Tracker) | **Adapt** | A migration project: ordered import jobs with reconciliation counts and sign-off |
| Scheduled jobs and run log | Batches | Job templates with run history | — | Cron jobs (Tracker) | **Adopt (SAP pattern)** | Job catalogue in code; company schedules; run log with result |
| List and record export | Export formats per screen | — | — | — | **Adopt** | Through the screen engine; permission-checked and logged |
| Full company data export | — | — | — | — | **New** | One archive of a company's data for portability and personal-data requests |
| Integration monitor | Run errors | Message monitoring, event error log | — | — | **Adopt** | Failed messages, retries and dead letters in one monitor, with re-run |
| Data freshness | — | — | — | `data_stale` alert (EI) | **Adopt (EI)** | A connection that stops delivering raises an alert |
| AI agents through MCP | — | — | MCP pattern | — | **Adopt (ERP4 pattern)** | Tools generated from commands; the agent acts with its own role and never approves |
| Saudi bank and government formats | — | Bank directories; local bank statement | — | Saudi HR connectors (NextComply) | **Adapt** | Connector catalogue; codes and formats are dated configuration |
| Branch-to-branch sync | Table integrations | — | — | — | **Leave** | One shared environment; nothing to synchronise |

*18 capabilities: adopted 11, adapted 3, improved 2, new 1, left out 1 (branch-to-branch sync).*
