# Company legal documents — provenance

The research record behind `algonova-erp/docs/design/modules/company-legal-documents.md`.

## Sources read

- **Algonova repos (main source):** AlgonovaTracker (`master` at `edd4148`). Migration `20261115000001_legal_documents.sql` (`legal_document_types` editable list; `legal_documents` with company, type, number, issuer, issue and expiry dates, renewal cost, currency, HTTPS link; `legal_document_renewals` history; `legal_document_mail` queue with Pending / Sending / Sent / Failed / Cancelled and milestones 60, 30 and 7 days; `legal_document_candidates()` sends only the latest milestone reached; `renew_legal_document()` moves the expiry and records a paid expense). `20261114000001_finance.sql` (renewals as expected expenses). `docs/ROADMAP.md` "Phase 5 decisions (6 Nov 2026)" and "Phase 6" (company documents expiring within 60 days on My Day).
- **Triosuite:** `reference/triosuite/modules/managment.md`: `ManagDocumentType`, `ManagDocuments` (parent document, type, assigned users and groups, issue and expiry dates). `hr.md`: `HrEmpDocuments`, `HrEmpDocumentCategories` and sub-categories (staff documents, out of scope here). `development.md`: `Sys_CompanyInfo` registration and tax numbers.
- **SAP S/4HANA:** nothing specific for company registrations; the structure follows validity periods on master data (`docs/sap-process-models.md`).
- **ERP4:** nothing recorded. No ERP4 code was read.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (LD-01 to LD-09).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Register of company and branch documents | Documents with type and dates | — | Documents per company (Tracker 5) | **Adopt (Algonova) + improve** | One register per company and branch; per-branch types need a branch |
| Type catalogue | Free type lists | — | Editable list of names | **Improve** | Dated catalogue per country with authority, validity, reminder days and source; Jordan and Oman inactive until confirmed |
| Renewal keeps history | One row, dates overwritten | — | Renewals table; expiry moves on the record | **Improve** | Each validity period is a term with its own certificate file; a new number is a new document |
| Reminders | — | — | 60, 30, 7 days to one mailbox; latest only | **Adopt (Algonova) + improve** | Per-type days; responsible person, mailbox and a renewal task; weekly repeat while lapsed |
| Responsible person | Assigned users and groups | — | Owner only | **Adopt + improve** | A named employee who renews; scope Own |
| Renewal cost to expenses | — | — | Paid Legal renewal expense; expected expense | **Adopt (Algonova)** | Through the expenses command, linked to term; none when zero |
| Link to company identifiers | Numbers on the company row | — | Locked legal identity (Tracker 10) | **Adopt + improve** | Same number; one reminder only |
| Confidential types, share packages | — | — | — | **New** | Field right; expiring link, every share logged |
| Lapsed state | — | — | Overdue on My Day | **Adopt** | Computed, never stored |

*9 capabilities: adopted 3, adopted and improved 3, improved 2, new 1.*

## Mapping from earlier systems (for phase 04 migration)

| Earlier record | Algonova record |
| --- | --- |
| Tracker `legal_document_types` | `legaldocs.document_type` (company additions; matching names map to the seeded type) |
| Tracker `legal_documents` | `legaldocs.document` with its current `term` |
| Tracker `legal_document_renewals` | Superseded `term` rows with their costs; linked to migrated expenses |
| Tracker `finance_settings.legal_reminder_email` | The company's documents mailbox setting |
| Tracker `legal_document_mail` | Not migrated; the schedule is rebuilt from current terms |
