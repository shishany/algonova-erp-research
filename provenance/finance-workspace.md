# Finance workspace and design language — provenance

The research record behind `algonova-erp/docs/design/modules/finance-workspace.md`.

## Sources read

- **Triosuite:** screens and menus of Accounting and Cash and Banks, used only as a count of screens to common tasks (recording a receipt and allocating it takes several screens).
- **SAP S/4HANA:** `docs/sap-fiori-findings.md`: overview page cards, My Inbox, situation handling; the receivables and payables overview pages as references for card content.
- **ERP4:** nothing recorded.
- **Algonova repos:** executive-intelligence `packages/ui`, its Button, KPI card and dashboards (some on demo data); algonova-erp `packages/ui` (Phase 01: Button variants primary, secondary, ghost, link, danger, accent; `KpiCard`).
- **Owner references:** the owner shared reference dashboards (card-based density) with the D6 brief. The images were not in either repository when this note was written, so the characteristics recorded here come from the brief only. **To do (owner):** add the images to `reference/ui-references/` in this repository so the next design pass can be checked against them.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (UX-01 to UX-09).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Card-based overview pages with dense, scannable cards | Grid-style menus, no cards | Overview pages with KPI, list and chart cards | EI dashboards and KPI cards | **Adopt + improve** | Same density as the owner's references; cards carry value, comparison, target, action and a peek at the rows |
| Click budget: records behind any KPI in two clicks | Several screens per task | Drill from card to list to app | — | **New (Algonova)** | Measured acceptance check on every role overview |
| Distinctive Algonova buttons | — | Standard Fiori buttons | Phase 01 Button | **New (Algonova)** | Pill primary, tinted secondary, one gold next-best-action per page, split create button |
| Friendly, plain-language interface | Technical labels | Dense enterprise labels | — | **New (Algonova)** | Plain words in both languages, friendly empty states, progressive disclosure, no jargon in labels |
| Dashboards on real KPI data only | — | Live analytical cards | EI demo data schema | **Improve** | Cards read the KPI registry; no demo data in the product; honest empty and stale states |
| Actions inside cards | — | Quick actions on cards | — | **Adopt (SAP) + improve** | Record a receipt or approve a bill from the card |
| Worklists per role for finance | — | My Inbox, situation handling | — | **Adopt** | Collector, payables officer, accountant and finance manager worklists |
| Group dashboard for the owner | — | — | — | **New** | Consolidated cards by company and group in the reporting currency |
| Command search and keyboard | — | Global search | — | **Adapt** | Type a number or name to go straight to the record; shortcuts for common actions |

*9 capabilities.*
