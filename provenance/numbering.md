# Numbering — provenance

The research record behind `algonova-erp/docs/design/core/numbering.md`.

## Sources read

- **Triosuite:** `reference/triosuite/modules/setting.md` and `development.md`: `SysSequences` 417 (prefix, length, company / year / month parts each with a separator, company-based flag, next sequence, date control, last mask, last date and last referenced record), `SysSequencesYear` 573, `SysSequencesMonth` 6,876, `SysSequenceCompanies`, `SysSequenceLogs` 38,973 (previous, current and next number, error message), `SysSequenceMissing` (gap register); procedures `SysSequences_Create`, `SysSequences_CreateSequencesYear`, `SysSequences_GenerateSequence` in `reference/triosuite/modules/general.md`; documents point to their series (`SequenceID`, `CustSeqID`, `FASeqID`, `StoreTransferSeqID`).
- **SAP S/4HANA:** `reference/sap/technology-and-extensibility.md` and `finance.md` (Manage Number Range Intervals; Determine Gaps in Document Number Ranges; `DocNumberGap` with gap reason, from / to, last date before and first date after the gap); `master-data.md` (internal and external number ranges per product type).
- **ERP4:** only what the architecture harvest map records (gapless series). No ERP4 code was read.
- **Algonova repos:** Executive Intelligence `util.next_code` (per-organisation counter with optional year in Riyadh time, prefix check, membership check) and `codePrefix` per entity; Tracker human-readable ids from Postgres sequences and `sync_id_sequences()` after import. ADR-0002 (invoice counter and previous-invoice hash kept for later e-invoicing).

## Where each part came from

The full rows are in `../harvest-matrix.csv` (NU-01 to NU-11).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Series with prefix, company, year and month parts | Yes, separators per part | Number range objects and intervals | — | Prefix + year | **Adopt (Triosuite)** | Pattern of tokens, including a Hijri-year token |
| Reset per year or month | Year and month tables | Interval per fiscal year | — | Year-scoped counter | **Adopt** | Reset rule on the series: never, yearly, monthly (Riyadh calendar) |
| Per-company counters | Company-based flag and company table | Per company code | — | Per organisation | **Adopt** | Scope per company (default), per branch, or group-wide |
| Gapless series | Not guaranteed; gaps detected after the fact | Buffering off for legal ranges | Gapless series | Postgres sequences (gaps possible) | **Improve** | Counter row locked in the document's own transaction; number given at issue / post, not at draft |
| Number log | Every number logged | — | — | — | **Adopt (Triosuite)** | Log of every number with its document, user and time |
| Gap detection and reasons | Missing-sequence register | Gap report with reasons | — | — | **Adopt both** | Report on demand and nightly; every gap needs a recorded reason |
| Date control | Number order follows date | — | — | — | **Adopt (Triosuite)** | On gapless series, a document cannot be dated before the last numbered one |
| Several series per document | Per screen | Number range per document type | — | — | **Improve** | Rule chooses the series (branch, subtype) like workflow start conditions |
| External numbers | — | External ranges | — | — | **Adopt (SAP)** | Series kind "external": the number is typed and checked for uniqueness and format |
| Setting the next number on migration | Manual | Interval status | — | `sync_id_sequences` | **Adapt** | Governed, logged command; only forward |
| E-invoicing counter | — | — | — | ADR-0002 | **New** | Never-reset invoice counter per company, separate from the visible number |

*11 capabilities: adopted 7, adapted 1, improved 2, new 1.*
