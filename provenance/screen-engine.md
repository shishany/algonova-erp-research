# Screen engine — provenance

The research record behind `algonova-erp/docs/design/core/screen-engine.md`.

## Sources read

- **Triosuite:** the engine tables in `reference/triosuite/modules/development.md` and `setting.md` (`Sys_Menus` 4,871, `Sys_Fields` 66,357, `Sys_FieldActions` 10,277, `Sys_MenuRules` 4,748, `Sys_Actions` 1,905, `Sys_MenuDrillDown` 1,749, `Sys_FieldListValues`, `SysLookUps`, `Sys_ObjectSearch`, `Sys_TableViews`, `SysUserMenuLayouts`, `Sys_MenuVersions`, `Sys_MenuTasks`, `Sys_CalendarSources`, `LayerID` on fields, rules, field actions and menus).
- **SAP S/4HANA:** `reference/sap/technology-and-extensibility.md` (Custom Fields, Custom Logic, Custom Business Objects, Data Source Extensions, Maintain Translations); `docs/sap-fiori-findings.md` §3 (role spaces with pages; overview, list report, object page, worklist, monitor, job, upload, KPI app types).
- **ERP4:** only what the architecture harvest map records (a metadata language with validation and versioning). No ERP4 code was read.
- **Algonova repos:** Executive Intelligence `packages/modules` (`defineEntity` with bilingual labels, list columns, filters, form sections, related lists, code prefix, status field governed by workflow, import catalogue).

## Where each part came from

The full rows are in `../harvest-matrix.csv` (SE-01 to SE-16).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Screens, fields, rules as data | Everything a row in `Sys_*`; one engine for desktop and web | Fixed apps; extension through key-user tools | Metadata language | EI `defineEntity` typed registry | **Adapt** | Typed definitions in code (EI) holding the full Triosuite element set |
| System and company layers | `LayerID` on menus, fields, rules, actions | Key-user extensions on top of standard, transported | — | — | **Improve** | Company layer is an overlay of versioned change sets; it can never delete or weaken a system element |
| Custom fields | Add a column and a `Sys_Fields` row (schema change) | Custom fields per business context, published to UI, reports and APIs | — | — | **Adopt (SAP) + adapt** | Typed custom fields per entity without runtime schema change; available in list, form, filters, import, API and print |
| Field actions | Set, clear, error, run procedure, with SQL condition | Custom logic (code) | — | — | **Improve** | Safe expression language; set, clear, compute, show/hide, require, read-only, warn, reject; no SQL, no procedures |
| Save rules | `Sys_MenuRules` with bilingual message, attachment or note required | Validations in custom logic | — | Database checks | **Adopt + improve** | Same model; enforced on the server in the command, not only in the client |
| Buttons | Procedure, API, open screen, print, message | Actions on object pages | — | Row actions | **Adapt** | A button runs only a command the module declares, a screen, a print template or an integration |
| Views | List, tree, calendar, Gantt, tiles, pivot | List report, object page, worklist, overview, monitor, job, upload | — | List and form | **Adopt both** | View types (Triosuite) plus page types (SAP) as one catalogue |
| Navigation | One module menu tree | Spaces by business role with pages | — | Workspaces per role | **Adopt (SAP)** | Role workspaces with pages, rearrangeable per company |
| Related records | Drill-down 1,749; cross documents with attachments and notes | Related apps, navigation | — | `related` lists | **Adopt** | Related lists declared per entity; document flow is its own service |
| Lists of values | `SysLookUps`, `Sys_FieldListValues` (bilingual) | Value helps, code lists | — | `lookup_value` | **Adopt** | Value lists, system or company, extendable by company |
| Saved searches and layouts | Personal and shared searches, grid, pivot and chart layouts | Variants | — | — | **Adopt** | Personal and shared saved views; layouts never change security |
| Definition versions | `Sys_MenuVersions` (118 snapshots) | Transport of extensions | Validation and versioning | Code review | **Improve** | Every company change set is validated, previewed, approved, versioned and can be rolled back |
| Labels and translation | 19,977 labels, 11 languages | Maintain Translations | — | en/ar catalogue with parity test | **Adopt** | Every label in Arabic and English, parity enforced in CI and on publish |
| Queries in definitions | SQL in filters, lookups, conditions, colours | — | — | — | **Leave** | Replaced by the expression language and typed queries |
| Logic in stored procedures on open, save, delete | Yes | — | — | — | **Leave** | Named commands in code |
| AI agents changing screens | — | — | Propose only | — | **New** | Agents propose a change set; a person approves |

*16 capabilities: adopted 8, adapted 2, improved 3, new 1, left out 2.*

## Mapping for migration

The legacy screen library (`Sys_Menus`, `Sys_Fields`, `Sys_FieldActions`, `Sys_MenuRules`) is loaded as a coverage test: each field type and control maps to an Algonova field type; field actions and rules whose condition is a simple comparison map to the expression language; those written as free SQL are listed for manual mapping.
