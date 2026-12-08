# Data model conventions — provenance

The research record behind `algonova-erp/docs/design/core/data-model-conventions.md`.

## Sources read

- **Triosuite:** `docs/triosuite-reference-map.md` §4 (masters, `CompanyID` on every table, posting profiles, one dimensions table); `Sys_CompanyInfo`, `Sys_CompanyBranches` (virtual and parent companies, national address); `Sys_AppModuleTables` (setup / master / transfer flags per table); `Currencies` (decimals per currency).
- **SAP S/4HANA:** `docs/sap-full-review.md` (business partner with time-dependent relationships and role extensions; master data governance); `docs/sap-process-models.md` (document lifecycles).
- **ERP4:** only what the architecture harvest map records (command bus, idempotency, immutable and balanced ledger entries). No ERP4 code was read.
- **Algonova repos:** Executive Intelligence `20261116000100_identity.sql` (`util.add_common_columns`, `util.same_org_fk`, import upsert key on `(organization_id, source_system, external_id)`, global tables marked by comment and checked by a guard test); Tracker `20261017000001_init.sql` (never delete: DELETE revoked; master data Draft / Verified; fill-once fields with change requests; `field_history`) and `20261109000001_riyadh_business_date.sql`.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (DM-01 to DM-14).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Company on every row | `CompanyID` everywhere, filtered by the app | Company code on documents | — | `organization_id` + RLS | **Adopt (EI)** | Enforced by RLS and a composite same-company key, not only by the application |
| Standard columns | Created / modified user and date on some tables | Admin data on objects | — | `add_common_columns` | **Adopt + extend** | Adds `active`, `version`, `source`, `external_id` everywhere, through one helper |
| Global vs company tables | Setup and master flags per table | Client-wide configuration | — | Global marked by comment, guard test | **Adopt (EI)** | Short declared list of global tables; everything else is company data |
| Same-company references | Not enforced | Not applicable | — | `same_org_fk` trigger | **Improve** | Composite foreign keys `(company_id, id)` instead of a trigger |
| Never delete | Deleted flags on some tables | Archiving, deletion flags | — | DELETE revoked; deactivate | **Adopt (Tracker)** | DELETE revoked for every application role on every table |
| Locked-once-filled fields | — | — | — | Fill-once fields with change requests | **Adopt (Tracker)** | Declared in the screen definition; change through a governed change request |
| Master record status | Active flag | Business partner blocking, governance | — | Draft / Verified | **Adapt** | Draft → active → blocked, plus `active`, for every master |
| Document shape | Header and lines; status; approval; final-approve posting | Typed documents, statuses, flow | Posting only after approval; immutable entries | — | **Adopt** | One shape for every document; posted documents are reversed, never edited |
| Exact decimals and currency | Decimal; decimals per currency | Amount + currency key everywhere | Exact decimals | Exact-decimal money in `@algonova/i18n` | **Adopt** | `numeric` with the currency on the same row; no cross-currency total without a dated rate |
| Business dates in Riyadh time | Server local time | Time zone per user | — | Riyadh business date function | **Adopt (Tracker)** | Business dates are `date` in Riyadh time; events are `timestamptz` |
| Dated configuration | Some values in setup tables | Customising with validity | — | Dated rates | **Improve** | One pattern: valid from / to, source reference, approval |
| Import keys | Import templates | Migration cockpit keys | — | `(org, source_system, external_id)` unique | **Adopt (EI)** | Same upsert key on every table |
| Optimistic concurrency | — | Locks | — | — | **New** | `version` on every row; commands carry the expected version |
| Dimensions on lines | One dimensions table for all journal lines | Account assignment objects | — | Workstreams | **Adopt (Triosuite)** | Lines carry a dimension set owned by finance |

*14 capabilities: adopted 10, adapted 1, improved 2, new 1.*
