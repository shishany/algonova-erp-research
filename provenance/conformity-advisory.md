# Conformity Advisory — provenance

The research record behind `algonova-erp/docs/design/modules/conformity-advisory.md`.

## Sources read

- **Algonova repos (the only real source):** AlgonovaTracker (`master` at `edd4148`), the Conformity Advisory area, which is in production. Migrations: `20261017000001_init.sql` (`services` with required and add-on documents, `regulations`, `zatca_tariff`, `saber_hs`, `hs_codes`, `products`, `models`, `brands`, `conformity_bodies`, `client_prices`, CA `jobs` with stages, `job_models`, `job_documents`, `certificates` with fill-once number and dates, `reg_updates`, `update_informed`, `md_status` draft / verified), `20261124000001_saber_tariff.sql` (`tariff_imports`, `tariff_import_rows`, `tariff_changes`, `hs_mappings` remembered per foreign code and country, `product_hs_history`, `hs_reviews`, `countries`), `20261128000001_tariff_import_steps.sql`, `20261130000001_tariff_preview_steps.sql` (preview and apply in steps of 2,000 under the 8-second limit), `20261129000001_saber_regulation_record.sql` (regulation per code), `20261126000001_saber_library.sql` (`manufacturers`, `brand_manufacturers`, `client_trademark_spellings`, `saber_sheets` in SABER's Product Details order with Copy, SABER English check), `20261127000001_saber_registrations.sql` (`client_registrations`), `20261201000001_certificate_register.sql` (`certificate_types` with renewal flag and renewal service, validity, CB office, renewal states, partner import of 16 columns, duplicate number check ignoring spaces, dashes and case), `20261202000001_certificate_reminders.sql` (reminder days by validity: 1 year or more 60/30/7, 3–6 months 30/14/3, 2 months or less 14/7/2), `20261203000001_certificate_renewals.sql` (`certificate_renewal_events`: Contacted, Renewal requested (creates the renewal request), Renewed, Not renewing, Expired, Reopen; expected income at the agreed price), `20261204000001_ca_daily_work.sql` (`cb_wait_alerts`: job With CB longer than N days, default 5), `20261205000001_portal_certificates.sql`, `20261206000001_hs_codes_one.sql`, `20261207000001_hs_assessments.sql` (`hs_assessments` stored as JSON per model, `hs_assessment_questions` to the client, precedents), `20261208000001_client_products.sql`, `20261210000001_end_clients.sql` (end clients under a logistics company; request file: end client, supplier, bill of lading), `20261211000001_certificates_search.sql` (Issued job creates its certificate; `shipment_certificates`; one search), `20261212000001_regulation_notices.sql` (`regulation_notices`, `_codes`, `_items` per affected product: Notified → Client decided → Certified or Closed; client emails held behind a switch), `20261215000001_job_sheet_import.sql` (one job per certificate group; per-model HS and registration jobs; self declaration as the outcome of registration), `20261217000001_saso_evidence.sql` (`saso_evidence` decisions final, `job_case_notes`, compliance pre-check service), `20261219000001_saso_pre_check.sql`, `20261220000001_saso_open_data.sql` (adapters per published dataset, 24-hour cache, 5 calls per second), `20261221000001_saso_copy.sql`, `20261222000001_saso_copy_search.sql` (local copy of the published data refreshed from a browser in Saudi Arabia; old copy removed per source by the owner's exception), `20261218000001_free_services.sql`. Docs: `docs/saber/SABER-LIBRARY.md`, `docs/ca/CA-PHASE-16.md`, `docs/ca/CA-PHASE-17.md`, `docs/ca/SASO-DATA-TEST.md`, `docs/ROADMAP.md` (Phases 15–20, free services).
- **Triosuite, SAP S/4HANA, ERP4:** no conformity or product registration capability. SAP's product compliance and trade compliance (`reference/sap/ehs-and-change.md`, `international-trade.md`) were read for patterns only: regulation lists per product, classification with history. Nothing taken except the history pattern, which the Tracker already has.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (CA-01 to CA-18).

| Capability | Algonova repos | Other sources | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- |
| An edition on the core, not its own clients, requests or jobs | CA keeps its own clients, requests, jobs (Tracker) | — | **Improve** | Clients are parties; requests and jobs are `requests-and-jobs.md`; the edition adds only its records and steps |
| Customs tariff as the only code list | ZATCA tariff loaded from Excel, preview, apply in steps (Tracker 15, 17) | SAP classification pattern | **Adopt (Algonova)** | On the integration upload pattern; tariff versions kept |
| What we know per code | Regulation, SABER category, base certificate, add-ons, verified (Tracker 17A) | — | **Adopt** | Dated knowledge rows with history |
| Foreign code helper | Remembered mappings per foreign code and country (Tracker 15) | — | **Adopt** | |
| HS code locked on products, replacement after tariff change | Fill-once, admin replacement with history (Tracker 15) | SAP change history | **Adopt** | Change through a command with reason; history kept |
| HS assessment from an outside assistant | Prompt built, JSON pasted, candidates checked, decision, questions to client (Tracker 17B) | — | **Adopt (Algonova)** | Same format; a direct AI call waits for the AI assistant (phase 09) |
| SABER library: trademarks and client spellings, manufacturers, products, models, sheets | Library with Copy and SABER English check (Tracker 15A2) | — | **Adopt (Algonova)** | Records in the edition's schema; sheet verification through workflow |
| Client registrations | Registrations per client (Tracker 15B) | — | **Adopt** | |
| Job sheet import | One job per certificate group, per-model jobs (Tracker 19A) | — | **Adopt (Algonova)** | Uses the integration upload pattern and the request and job commands |
| Conformity stages on jobs | Preparing … With CB, Issued, Rejected (Tracker) | — | **Adapt** | Sub-stages mapped to the generic job statuses; outcome separate |
| Waiting on the conformity body alert | Job With CB more than 5 days (Tracker 16D) | — | **Adopt** | Days as dated configuration |
| Certificate register with types, validity, renewals | Register, types, renewal states, partner import (Tracker 16A, 16C) | — | **Adopt (Algonova)** | Renewal states recorded as events; Due and Expired computed |
| Certificate reminders by validity | 60/30/7, 30/14/3, 14/7/2 (Tracker 16B) | — | **Adopt** | Reminder days as dated configuration per validity band |
| Renewal request from a certificate | One click creates the renewal request (Tracker 16C, 16E) | — | **Adopt** | Through the request command; portal can request renewal |
| Shipment certificates | Recorded on the job, never in the register (Tracker 18C) | — | **Adopt** | |
| End clients and the request file | End clients under a logistics company; supplier and bill of lading (Tracker 18B) | — | **Adopt + adapt** | End clients are parties with the *end client of* relationship (`parties.md`); request file fields on the conformity request detail |
| Regulation notices | Notice, affected products, tracking, client emails off by default (Tracker 18D) | — | **Adopt (Algonova)** | Client messages through notifications, off by default per company |
| SASO evidence and published data | Evidence per model, final decisions, local copy of published data refreshed from Saudi Arabia (Tracker 20) | — | **Adopt + adapt** | Reference copy as versioned reference data; refresh as a job; decisions final, new check = new record |

*18 capabilities: adopted 16 (two of them adapted in part), adapted 1, improved 1 (the edition rule). Nothing left out: the whole area moves across.*

## Mapping from earlier systems (for phase 04 migration)

| Earlier record | Algonova record |
| --- | --- |
| Tracker `clients` (CA) | Parties (`parties.md`); company file fields (type: importer, local factory, logistics / broker, other) → `conformity.client_profile` |
| Tracker end clients (`clients.parent_client_id`) | Parties + *end client of* relationship; SABER account reference → client profile (never a password) |
| Tracker `services` (CA) with documents | Products of kind *service* (business line conformity advisory) with required-document checklists (`products-and-services.md`) |
| Tracker `zatca_tariff`, `hs_codes`, `saber_hs`, `regulations`, `hs_mappings`, `product_hs_history`, `tariff_*` | `conformity.tariff_version`, `tariff_line`, `code_knowledge`, `regulation`, `foreign_code_mapping`, `client_product_code_history` |
| Tracker `products`, `models`, `brands`, `manufacturers`, `client_trademark_spellings`, `saber_sheets` | `conformity.client_product`, `model`, `trademark`, `manufacturer`, `trademark_spelling`, `saber_sheet` |
| Tracker `client_registrations` | `conformity.registration` |
| Tracker CA `jobs` (stage, CB office, scheme, test report date, certificate fields), `job_models` | `work.job` + `conformity.job_detail` + `conformity.job_model` |
| Tracker `certificates`, `certificate_types`, `certificate_renewal_events`, `certificate_reminders` (sent) | `conformity.certificate`, `certificate_type`, `certificate_event`; sent reminders to notification history |
| Tracker `shipment_certificates` | `conformity.shipment_certificate` |
| Tracker `hs_assessments`, `hs_assessment_questions` | `conformity.hs_assessment`, `assessment_question` |
| Tracker `regulation_notices` and items | `conformity.regulation_notice`, `notice_code`, `notice_item` |
| Tracker `saso_evidence`, `job_case_notes` | `conformity.evidence`; case notes → internal notes on the job (collaboration) |
| Tracker `saso_copy*` | Not migrated: refreshed again into `conformity.published_record` |
