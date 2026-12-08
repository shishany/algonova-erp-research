# CRM — provenance

The research record behind `algonova-erp/docs/design/modules/crm.md`.

## Sources read

- **Algonova repos (main source):** AlgonovaTracker (`master` at `edd4148`, 7 Dec 2026). Migrations: `20261106000001_opportunities.sql` (`opportunities`, `opportunity_activities`: stage history), `20261107000001_core_business.sql` (`client_contacts`), `20261108000001_quotations.sql` (`quotations`, `quotation_lines`, parked), `20261213000001_crm.sql` (Phase 18E: accounts are the shared `client_directory`, `account_status` Prospect / Active / Inactive, `zoho_crm_id`; contacts with one primary; deals per workstream with stages New, Qualified, Proposal sent, Negotiation, Won, Lost (reason), On hold; `crm_activities` call, meeting, email note, follow-up; `link_won_deal`), `20261223000001_ca_contacts.sql` (21A1: contact roles Decision maker, SABER / operations, Finance / billing, Logistics, Other; preferred language; primary contact kept in step with the record; duplicate warning on email or last 9 digits of the mobile; links Requested by, Signatory, Billing contact, portal user), `20261224000001_shared_contacts.sql` (21A2: one contact per person across workstreams, `contact_workstreams`, merge with `merged_into`, never deleted), `20261225000001_ca_deal_services.sql` (21A3: `opportunity_services` with optional quantity, estimate from client prices else standard prices, Won deal → request), `20261226000001_crm_pipeline.sql` (21B1: `change_deal_stage` as the only way to move a deal, `crm_stage_probabilities` per workstream with deal override, `lost_reason_code`, `review_on` for On hold, `stage_since`, `opportunity_contacts` Decision maker / Influencer / User, stale deal after 14 days without activity, computed lifecycle Lead / Prospect / Active client / Inactive, `record_request_won`). `docs/ROADMAP.md` (vision, Phase 18E, 21A, 21B decisions). Executive Intelligence `20261117000300_crm.sql` (`crm_lead` with `crm_lead_status_history`, `crm_pipeline_stage`, `crm_opportunity_stage_history`, `crm_quotation`, `crm_activity`, `crm_sales_target`).
- **Triosuite:** `reference/triosuite/modules/crm.md`: `CRMAccounts` (type, parent, customer link, industry, account manager, lead source, competitor, last activity status), `CRMAccountContacts` (role, primary), `CRMAccountTeams` (salesman, product category, monthly target), `CRMActivities` (type, status, result type, action type, priority, assigned from / to, worked hours, map link), `CRMOpportunities` (stage, type, sales division, salesman, lead source, value with exchange rate and main-currency value, costing and profit, customer budget, broker and commission, estimated closing date, quotation link), `CRMOpportunityProducts`, `CRMOpportunityStages`, `CRMCampaigns`, `CRMCompetitors`, `CRMIndustries`, `CRMLeadSources`, `CRMParameter` (numbering).
- **SAP S/4HANA:** `reference/sap/sales-and-billing.md` (sales inquiries and quotations, partner functions on sales documents). `docs/sap-full-review.md` sales section. SAP's CRM is a separate product and was not studied.
- **ERP4:** nothing specific to CRM is recorded in the architecture harvest map.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (CM-01 to CM-16).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Account = the client record | CRM account cross-linked to the customer | Business partner | Accounts are the shared client directory (Tracker 18E) | **Adopt (Algonova)** | The account is the party (`parties.md`); CRM keeps no copy of names or addresses |
| Lifecycle per line of business | Account type | — | Computed Lead / Prospect / Active / Inactive per workstream (Tracker 21B1) | **Adopt (Algonova)** | Computed per company and business line from deals, agreements and requests; never typed |
| Leads before a party exists | — (accounts only) | — | `crm_lead` with status history (EI) | **Adapt** | Light lead record; qualifying creates or links a draft party through the party command |
| Contacts with roles and language | Contacts with role and primary | Contact person relationship | Roles, language, notes, one per person across workstreams (Tracker 21A) | **Adopt (Algonova)** | Contacts are `contact of` relationships on person parties; CRM adds buying roles on deals |
| Deal pipeline and stages | Stages, types, salesman, value | Quotation-based | Fixed stages incl. On hold with review date (Tracker 21B1) | **Adopt (Algonova) + improve** | Stages as configuration per business line with a fixed outcome set (open, won, lost, on hold) |
| Stage moves through one command | — | — | `change_deal_stage` only (Tracker 21B1) | **Adopt (Algonova)** | Same rule; every move is a stage history row and a timeline entry |
| Probability per stage with override | — | — | Per workstream, deal override returns on stage change (Tracker 21B1) | **Adopt (Algonova)** | Same, dated configuration per business line |
| Lost reasons | — | Rejection reasons | Fixed list, Other needs a note (Tracker 21B1) | **Adopt** | Value list per company; *Other* needs a note |
| Deal services and estimate | Opportunity products | — | Services with quantity, estimate from client price else standard (Tracker 21A3) | **Adopt + improve** | Estimate through price determination (`products-and-services.md`), in the deal currency, tax not included |
| Buying roles on a deal | — | Partner functions | Decision maker, Influencer, User (Tracker 21B1) | **Adopt** | Deal contacts with role |
| Activities and follow-ups | Activities with type, status, result, worked hours | — | Call, meeting, email note, follow-up on My Day (Tracker 18E) | **Adapt** | Activities are core collaboration timeline entries typed by CRM; follow-ups are tasks with due dates in the notifications digest |
| Stale deals and On hold reviews | — | — | 14 days without activity; review date on My Day (Tracker 21B1) | **Adopt** | Threshold as dated configuration; alerts through notifications |
| Won deal hand-off | Quotation link | Quotation → order | Won deal → request, project or job (Tracker 18E, 21A3) | **Improve** | One command offers: create agreement draft, request, or project, linked through document flow |
| Quotations | Sales quotations | Quotations with versions | Quotations parked (Tracker); `crm_quotation` (EI) | **Improve** | Quotation with versions, price determination, tax summary, bilingual print, discount approval |
| Account teams and targets | Account teams with monthly target | — | `crm_sales_target` (EI) | **Leave (to phase 08)** | Targets belong with commission and KPIs; phase 08 |
| Campaigns, newsletters, competitors | Campaigns, newsletters, competitors | — | Lead base in an external CRM | **Leave (to phase 09)** | Marketing module; phase 04 imports leads only |

*16 capabilities: adopted 9, adapted 2, improved 3, left out 2 (targets to phase 08, campaigns to phase 09).*

## Mapping from earlier systems (for phase 04 migration)

| Earlier record | Algonova record |
| --- | --- |
| Tracker `client_directory` (accounts) | Party (already migrated by `parties.md`); `account_status` is not migrated (lifecycle is computed) |
| Tracker `zoho_crm_id` on accounts and contacts | Party external identifier with `source = external CRM` |
| Tracker `client_contacts` + `contact_workstreams` | Person parties + `contact of` relationships (by `parties.md`); contact roles → relationship purposes and CRM contact roles; workstreams → business lines on the relationship |
| Tracker `opportunities` | `crm.deal`: workstream → business line; stage values mapped one to one; value and currency; owner; expected close; `lost_reason_code`; `review_on` |
| Tracker `opportunity_activities` (stage history) | `crm.deal_stage_history` (with the original timestamps) |
| Tracker `opportunity_services` | `crm.deal_line` |
| Tracker `opportunity_contacts` | `crm.deal_contact` |
| Tracker `crm_stage_probabilities` | `crm.stage` probabilities per business line |
| Tracker `crm_activities` | Collaboration activities typed by CRM; open follow-ups → CRM follow-up tasks |
| Tracker `quotations` (parked) | Imported read-only as *archived* quotations with their lines |
| Tracker deal links (`link_won_deal`, `won_ws_request_id`) | Document-flow links deal → request / agreement / project |
