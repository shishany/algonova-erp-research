# Document flow — provenance

The research record behind `algonova-erp/docs/design/core/document-flow.md`.

## Sources read

- **Triosuite:** `Sys_MenuCrossDocuments` 34 (linked screen by field, show attachments, notes and comments of linked documents), `Sys_MenuDrillDown` 1,749, `Sys_MenuProcess` 12 (process map between screens) in `reference/triosuite/modules/development.md`; source-document columns across sales, procurement and materials tables (e.g. order lines pointing to quotation lines); `docs/triosuite-reference-map.md` §5 (document → final approval → posting).
- **SAP S/4HANA:** `docs/sap-full-review.md` (process-flow objects linking delivery ↔ sales document ↔ billing ↔ freight order ↔ returns; "a document flow view on every document"); `reference/sap/finance.md` apps Display Document Flow and Display Process Flow (receivables and payables); reference document fields on purchase and sales items in `docs/sap-process-models.md`.
- **ERP4:** only what the architecture harvest map records (reversal instead of editing posted entries). No ERP4 code was read.
- **Algonova repos:** Tracker quotation → agreement → jobs → certificates chain (`20261108000001_quotations.sql`, `20261101000003_request_jobs.sql`: lines locked once jobs exist); Executive Intelligence `related` lists and `credited_invoice_id` on invoices.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (DF-01 to DF-10).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Link to the source document | Source columns per table | Reference document on items | — | Foreign keys per pair | **Improve** | One link register for every pair, at header and line level |
| Flow view on every document | Cross documents (34 pairs) | Document flow / process flow apps | — | Related lists | **Adopt (SAP)** | Upstream and downstream tree on every object page |
| Create from (copy) | Procedures per pair | Copy control | — | Quotation → agreement | **Adapt** | Copy rules declared by the target module; open quantity computed from links |
| Open / partly / fully followed | Per module flags | Status per item from flow | — | Lines locked once jobs exist | **Adopt** | Follow-up status computed from links, with tolerance as dated configuration |
| Reversal and cancellation in the flow | Reverse procedures | Reversal documents in flow | Reverse, never edit | — | **Adopt** | Reversal is a linked document; cancelling a source with live followers is blocked |
| Attachments and notes along the chain | Show attachments, notes, comments of linked documents | — | — | — | **Adopt (Triosuite)** | Optional per link type |
| Document registry | — | Journal entry and document headers searchable | — | — | **New** | Thin index of every document for search and the flow view |
| Cross-company pairs | Virtual / parent companies | Intercompany | — | Shared clients across companies | **Adapt** | Mirror link; each company sees only its own side |
| Restricted documents in the flow | — | Authorisation check per node | — | — | **Adopt** | Nodes the user may not see show type only |
| Process map | `Sys_MenuProcess` (12) | Process flow | — | — | **Adapt** | Process map generated from the declared copy rules |

*10 capabilities: adopted 5, adapted 3, improved 1, new 1.*
