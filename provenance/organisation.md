# Organisation — provenance

The research record behind `algonova-erp/docs/design/modules/organisation.md`.

## Sources read

- **Triosuite:** `reference/triosuite/modules/development.md`: `Sys_CompanyInfo` (legal names, registration code, tax number, virtual company, parent companies, currency, date and time format, time zone, national address, decimals, plus SMTP, SMS and file-size settings), `Sys_CompanyBranches` (main branch, time zone, map, allowed distance for attendance). `hr.md`: `HrOrganizations` (tree with type, category, manager position, project, site, store, currency, employee sequence, email), `HrOrgPositions`, `HrOrgTypes`, `HrOrgCategories`. `materials.md`: `InvSites` (factory flag, companies), `InvStores` (site, type, branch, consignment customer, refill from), `InvLocations`, `InvRacks`, `InvShelves`, `InvBins`. `projects.md`: `ProjectTable` (customer, dates, amounts, currency, site, store, portfolio, parent project), `ProjectTypes`. `accounting.md`: `Dimensions` (one row per journal-line split: organisation, organisation category, employee, project and task, investment, asset, sales division, product, site, store, vehicle, property, budget line; allocation percentage or amount; automatic flag), `LedgerPeriods`.
- **SAP S/4HANA:** `docs/sap-process-models.md` (cost centres with validity periods, category, responsible person and department, standard hierarchy; account-assignment segment on lines: cost centre, profit centre, functional area, business area, WBS, segment; validity periods on master data); `reference/sap/finance.md` app list (cost centres, commitments by cost centre).
- **ERP4:** nothing specific is recorded. No ERP4 code was read.
- **Algonova repos:** Tracker `20261102000006_shared_clients_companies.sql` (`legal_entities`: country, currency SAR / JOD / OMR, legal name, registration number), `20261118000001_review_fixes.sql` (`legal_entity_history` for legal name and registration number), `20261102000005_workstreams.sql` (`workstreams`), `20261111000001_workstream_engine.sql` (`ws_projects`), `riyadh_today()`. Executive Intelligence `20261116000100_identity.sql` (`organization` with currency, fiscal year start month and a constant VAT rate; `business_unit` tree with type; `hr_department` tree with manager; `location`), `20261117000100_reference.sql` (`fin_cost_center` linked to department and business unit; `fin_period`), `20261117000500_projects.sql` (`prj_project`).

## Where each part came from

The full rows are in `../harvest-matrix.csv` (OG-01 to OG-13).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Company legal details | Legal names, CR, tax number, address | Company code | — | Legal entities with history (Tracker) | **Adopt** | Identifiers and national address on the company; legal-name changes kept as dated history |
| Virtual and parent companies | Virtual flag, parent list | Consolidation units | — | — | **Adapt** | Group through the parent company; virtual companies replaced by record sharing |
| Branches | Main branch, time zone, map, attendance distance | Business places | — | — | **Adopt** | Branch with national address, location and attendance radius; row scope and dimension |
| Department tree | Organisation tree with type, manager position, site, store | Org units | — | Department tree with manager (EI) | **Adapt** | Department tree with manager and default cost centre; positions stay with HR |
| Cost centres | Organisation unit used as the cost object | Cost centres with validity periods and hierarchy | — | Cost centre linked to department (EI) | **Adopt (pattern)** | Own dated records with hierarchy groups and responsible person; **driven by departments from 9 Dec 2026** (see below) |
| Business lines | — | Profit centre, segment | — | Workstreams (Tracker); business units (EI) | **Adopt (Algonova)** | A standard dimension for each line of business |
| Sites and warehouses | Sites → stores; locations to bins | Plants, storage locations | — | — | **Adapt** | Site and warehouse here; storage locations and bins in phase 06 |
| Projects as a dimension | Rich project table | WBS as account assignment | — | Projects (EI, Tracker) | **Adapt** | A light project record here; the project module extends it in phase 08 |
| Dimension catalogue | One dimensions table per line split | Account-assignment objects | — | Workstreams | **Improve** | Declared dimension types with value sources; finance's dimension sets use them |
| Default dimensions | Automatic dimension flag | Derivation rules | — | — | **Adapt** | Defaults from the person's department, the project, the warehouse or the product |
| Fiscal calendar | Ledger periods by fiscal year | Fiscal year variants | — | Fiscal year start month (EI) | **Adapt** | Fiscal calendar per company; periods opened by finance |
| Working calendar | HR calendars | Factory calendar | — | Riyadh business date (Tracker) | **Adapt** | Working week and public holidays as dated configuration |
| Service settings on the company row | SMTP, SMS, file sizes | — | — | — | **Leave** | Each service keeps its own configuration |

*13 capabilities: adopted 4, adapted 7, improved 1, left out 1 (service settings on the company row).*

### Change of 9 December 2026: departments drive cost centres (OG-14 to OG-16)

The owner changed OG-05 (ADR-0008, superseding ADR-0007 organisation decision 1 in part). Cost centres stay separate dated records, but HR's department structure sets them up and finance confirms rather than re-enters.

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Departments drive cost centres (OG-14) | Organisation unit is the cost object | Cost centre master data with a responsible person | EI `fin_cost_center` linked to `hr_department` | **Adopt + improve** | Automatic mode creates the cost centre with the department; renames, moves, merges and closures carry over on the same date; finance confirms category, roll-up and readiness; unconfirmed accepts costs but is flagged |
| Mapping and splits (OG-15) | Dimension rows with allocation | Distribution rules | — | **Adapt** | Several departments to one cost centre, or one split by percentage from a date; map-to-existing mode with a worklist |
| Person cost split (OG-16) | Employee dimension with allocation | Activity allocation | — | **Adapt** | Personal split by percentage from a date overrides the department default |

Nothing is copied from the studied systems; the structure uses Algonova's own terms (`organisation.md` §3.4).

## Mapping from earlier systems (for phase 04 migration)

| Earlier record | Algonova record |
| --- | --- |
| Tracker `legal_entities` (+ history) | `core.company` (created in phase 02) with identifiers; history imported as dated legal-name rows |
| Tracker `workstreams` | Business line values |
| Tracker `ws_projects` | Project dimension records with the business line and customer |
| Executive Intelligence `business_unit`, `hr_department`, `fin_cost_center` | Business line, department and cost centre (when that solution moves) |
