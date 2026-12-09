# Daily overview — provenance

The research record behind `algonova-erp/docs/design/modules/daily-overview.md`.

## Sources read

- **Algonova repos (main source):** AlgonovaTracker (`master` at `edd4148`). `src/components/views/my-day-view.tsx` (quick add, my tasks first, work, money cards for finance access only, renewals, company documents and commission for the platform owner, projects; one query per card, with workstream-fixed variants). `20261122000001_notifications.sql` (`my_due_items()`, `morning_mail` one per person per day at 07:00 Riyadh, claim / finish with retries, opt-out). `docs/ROADMAP.md` "Phase 6 decisions" (My Day cards), "Phase 12 decisions" (My Day for everyone).
- **Triosuite:** `reference/triosuite/modules/setting.md` (`SysToDo`, `SysNotes`; no overview page: each user opens screens from a menu tree).
- **SAP S/4HANA:** `docs/sap-fiori-findings.md` (overview page with cards per role; situation handling with a suggested action; one My Inbox for approvals).
- **ERP4:** nothing recorded. No ERP4 code was read.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (DO-01 to DO-07).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| My day page | — | Overview page with cards | My Day | **Adopt (Algonova) + adopt (SAP)** | Fixed card order, each shown by right |
| Day-item contract | — | Cards bound to services | One query per card | **Improve** | Modules publish items; the page computes nothing |
| Morning digest | — | — | 07:00 email per person | **Adopt (Algonova) + improve** | Same items as the page; section per company |
| Approvals beside tasks | — | My Inbox | — | **Adopt (SAP)** | Count and oldest; the inbox decides |
| Alerts with action | — | Situation handling | Deal alerts | **Adopt (SAP)** | KPI alerts in phase 08 |
| Home page rule | — | Launchpad by role | Owner only | **Improve** | Everyone's home; role overview one click away |
| Company switch | — | — | Per workstream rows | **Adapt** | One company at a time; digest per company |

*7 capabilities: adopted 3, improved 2, adapted 1, adopted from SAP 1.*

## Mapping from earlier systems (for phase 04 migration)

| Earlier record | Algonova record |
| --- | --- |
| Tracker My Day card queries | Day items published by each module |
| Tracker `notification_prefs` (morning email on or off) | `dayview` preference |
| Tracker `morning_mail` | Not migrated; the digest is rebuilt |
