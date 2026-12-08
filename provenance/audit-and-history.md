# Audit and change history — provenance

The research record behind `algonova-erp/docs/design/core/audit-and-history.md`.

## Sources read

- **Triosuite:** `reference/triosuite/modules/setting.md`: `SysLogTable` (old and new value per field, user, date, user session), `SysUserLogs`, `SysUsedRecords` (who has a record open, from which application, and who closed it), `SysUserPrintLog` (print count per user and record), `SysActionLogs` (button results), `SysAPILogs`, `Sys_DevelopmentLogs` (old and new definition data); `SysWorkflowTrans` (approval history).
- **SAP S/4HANA:** change documents on most objects (e.g. `C_CostCenterChangeDocument`, `C_ProfitCenterChangeDocument`: object, table key, field, type of change, old and new value) in `reference/sap/finance.md`; Audit Journal; Business Configuration Change Logs; Security Audit Log; Application Logs; read-access logging (`docs/sap-full-review.md`).
- **ERP4:** only what the architecture harvest map records (every write a command, audited with before and after values). No ERP4 code was read.
- **Algonova repos:** Executive Intelligence `audit.change_log` with a generic trigger (old and new row as JSON, actor, time, organisation; admins only); Tracker `field_history` (one row per changed field, linked to the approving change request) and the `change_requests` table with `decide_change_request()`.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (AU-01 to AU-12).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Field-level change history | Old / new per field | Change documents per object | Before and after | Row JSON (EI); per field (Tracker) | **Adopt + improve** | One row per record change with the changed fields, linked to the command and its reason |
| Command log | Action logs | Application logs | Every write a command | — | **Adopt (ERP4 pattern)** | Who, on whose behalf, channel, idempotency key, result |
| Locked-field change requests | — | Governance change requests | — | Change request approved by admin | **Adopt (Tracker)** | Through the workflow engine; history shows the approving request |
| Who opened / printed / exported | Used records; print log | Security audit log | — | — | **Adopt** | Access log for sign-in, export, print, sensitive view |
| Sensitive read logging | — | Read-access logging | — | — | **Adopt (SAP)** | Driven by the field classification |
| Configuration change log | Development logs; menu versions | Business configuration change logs | — | — | **Adopt** | Config changes are versioned change sets; their log is the history |
| Append-only storage | Ordinary table | — | — | Admin-read only | **Improve** | Insert-only schema; no update or delete grants |
| Tamper evidence | — | — | — | — | **New** | Daily hash seal per company over the audit rows |
| Audit trail for the ledger | Journals per voucher | Audit Journal | Immutable entries | — | **Adapt** | Finance shows postings; this service shows who caused them |
| History tab on every record | Log screen per table | Change log apps per object | — | — | **Improve** | One timeline per record: field changes, workflow actions, comments |
| Retention | — | Archiving | — | — | **New** | Dated configuration per record class |
| Who has a record open | Used records | Locks | — | — | **Leave** | Optimistic concurrency (`version`) replaces locking; presence belongs to collaboration |

*12 capabilities: adopted 6, adapted 1, improved 2, new 2, left out 1 (record locking).*
