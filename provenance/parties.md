# Parties — provenance

The research record behind `algonova-erp/docs/design/modules/parties.md`.

## Sources read

- **Triosuite:** `reference/triosuite/modules/accounting.md`: `CustTable` (65 columns: parent and invoice-to customer, group and type, posting profile, payment term, receipt method, credit limit and exceed tolerance, consider parent credit, credit blocked, allow overdue, ignore credit limit, allow invoices / receipts, CR number and city of issue, full national address, separate emails for orders and invoices, tax number, tax group, tax exemption number, sales person, `VendID` cross-link, `CustUserID` portal link; the same table is re-labelled for patients, investors and insurance companies), `VendTable` (55 columns, mirror of the customer), `CustGroups` / `VendGroups` (sequence, posting profile, payment term, tax group, credit flags, B2B flag), `CustTypes`, `CustContacts` (role, primary contact, phones, email), `VendBankAccounts` (IBAN, SWIFT, default, status), `CashPaymentTerms` (months, days, discount, grace, instalments). `hr.md`: `HrEmpTable` (126 columns: national ID, four-part names in Arabic and English, organisation and position, user link). `general.md`: `GenCountries` (nationality names), `GenCities` (4,153 rows), `GenContactRoles`, `GenContactReferenceTypes`. Reference map §4 (customer referenced by 63 tables, employee by 167).
- **SAP S/4HANA:** `reference/sap/master-data.md`, Manage Business Partner Master Data (customer and supplier extensions by company code, sales area and purchasing organisation; posting, order, delivery, billing, payment and purchasing blocks; dunning; withholding tax with exemptions; email, phone and fax per address with default flags), Manage Business Partners (time-dependent relationships, contact person with function, department, VIP and own address), Evaluate Data Quality and Configure Matching (quality rules and scores, duplicate matching, consolidation), change request analysis. `docs/sap-full-review.md` master data section.
- **ERP4:** nothing specific to parties is recorded in the architecture harvest map. No ERP4 code was read.
- **Algonova repos:** Tracker `20261017000001_init.sql` (`clients`: CR, VAT, short address, bank details, status Prospect / Active / Inactive; master status draft / verified), `20261102000006_shared_clients_companies.sql` (`client_directory` shared across workstreams, `client_workstreams`, `legal_entities`), `20261107000001_core_business.sql` (`client_contacts` with role), `20261224000001_shared_contacts.sql` (one contact per person across workstreams, merge by same email or mobile with `merged_into`, never deleted), `20261110000001_sales_commission.sql` (`salespeople`, `client_referrals`). Executive Intelligence `20261117000300_crm.sql` (`crm_customer` with Saudi VAT pattern `3…3` of 15 digits, credit limit, payment term days; `crm_contact` with `is_primary`), `20261128000100_ajlan_foundation.sql` (`kb_norm` / `kb_fold` Arabic normalisation and trigram matching), `20261117000100_reference.sql` (`data_quality_status`).

## Where each part came from

The full rows are in `../harvest-matrix.csv` (PA-01 to PA-17).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| One record per organisation or person | Separate customer and vendor tables, cross-linked | Business partner with roles | — | Shared client directory (Tracker) | **Adopt (pattern) + improve** | One party with kind; customer, supplier, contact, employee and partner are roles; no cross-link columns |
| Company-specific role settings | One row per company | Extensions per company code and sales area | — | Client per workstream link | **Adapt** | One role row per company with payment terms, currency, credit and posting group; shared parties keep settings per company |
| Groups that default settings | Groups with sequence, posting profile, terms, tax group | Account groups | — | — | **Adopt (Triosuite)** | Group per role gives defaults; a group change never silently rewrites parties |
| Contacts | Contacts per customer, role, primary | Contact person relationship | — | One contact across workstreams, merge (Tracker) | **Adopt + improve** | A contact is a person party linked by a relationship; one person can serve several organisations |
| Relationships with validity | Parent, invoice-to | Time-dependent relationships | — | Shared clients and end clients | **Adapt** | Typed relationships with valid from / to |
| Saudi national address | Building, additional and unit numbers, short address | Several addresses with validity | — | Short address (Tracker) | **Adopt + extend** | Several addresses per party with purpose and validity; national address validated |
| Identifiers | CR, tax and exemption number columns | Tax numbers by category | — | VAT check (EI); fill-once (Tracker) | **Improve** | Identifier rows with type, issuer and validity; format checks as dated configuration; locked once filled |
| Communication channels | Phone, mobile, fax, order and invoice emails | Channels with default flags | — | — | **Adapt** | Channels with purpose and default; mobiles in international format |
| Bank accounts | Vendor bank accounts with status | Bank details, IBAN derivation | — | IBAN on client (Tracker) | **Improve** | IBAN check; a change needs a second person's approval and holds payments until confirmed |
| Credit control | Limit, tolerance, parent credit, blocks, overdue | Credit management | — | Credit limit (EI) | **Adapt** | Per company customer role; dated limit with approval; checks run in sales and finance |
| Blocks | Allow invoices / receipts flags | Typed blocks with reasons | — | Draft / verified | **Adapt** | Draft → active → blocked, plus typed blocks per role with reason |
| Duplicate check and merge | — | Matching and consolidation | — | Merge by email or mobile (Tracker); Arabic folding (EI) | **Adopt (Algonova) + improve** | Block on same VAT or CR; warn on similar folded names, email, mobile; merge command keeps the merged record |
| Data quality and governance | — | Change requests, quality scores | — | Data quality status (EI); change requests (Tracker) | **Adapt** | Completeness score per role; activation approval; change requests for locked fields |
| Employee as a party | Separate employee table | Employee as business partner role | — | Employee (EI); salespeople (Tracker) | **Adapt** | Person party holds identity and contact data; the HR employment record (phase 07) refers to it |
| Four-part names | First to family name in both languages | Name 1–4 | — | — | **Adopt (Triosuite)** | Optional four-part names for persons; display name derived |
| Portal link | Customer and vendor user | — | — | Client portal (Tracker) | **Adopt** | Portal user tied to one party through the security model |
| Customer table re-labelled per industry | Patients, investors, insurers on the customer table | — | — | — | **Leave** | Industry modules add their own roles instead |

*17 capabilities: adopted 7, adapted 7, improved 2, left out 1 (re-labelling one table per industry).*

## Mapping from earlier systems (for phase 04 migration)

| Earlier record | Algonova party |
| --- | --- |
| Tracker `clients` / `client_directory` | Organisation party with customer role (status Prospect → draft, Active → active, Inactive → blocked) |
| Tracker `client_contacts` (after the 21A2 merge) | Person party + *contact of* relationship; `merged_into` rows imported as merged |
| Tracker end clients | Organisation party + *end client of* relationship |
| Tracker `salespeople` | Person party with partner or employee role (commission module decides) |
| Tracker bank fields on clients | Bank account row, state *confirmed* only after review |
| Triosuite `CustTable` + `VendTable` with `VendID` / `CustID` | One party with both roles |
