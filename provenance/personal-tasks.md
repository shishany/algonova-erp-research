# Personal tasks — provenance

The research record behind `algonova-erp/docs/design/modules/personal-tasks.md`.

## Sources read

- **Algonova repos (main source):** AlgonovaTracker (`master` at `edd4148`). Migration `20261120000001_personal_tasks.sql` (`personal_tasks`: title, notes, due date, priority High / Normal / Low, status To do / In progress / Done, visibility private / shared, repeat none / daily / weekdays / weekly / monthly, optional workstream, client, project or job links; `personal_next_due()` with the Sunday to Thursday week; completing a repeating task creates the next once; no owner or admin bypass for private tasks). `20261122000001_notifications.sql` (`notifications`: assigned, due tomorrow, overdue once, at risk). `docs/ROADMAP.md` "Phase 12 decisions (6 Nov 2026)".
- **Triosuite:** `reference/triosuite/modules/setting.md`: `SysToDo` (description, notes, due and completed dates) and `SysNotes` (record link, private flag, reminder date, completed, assigned users and groups).
- **SAP S/4HANA:** `docs/sap-fiori-findings.md` (My Inbox for approvals, kept separate from tasks).
- **ERP4:** nothing recorded. No ERP4 code was read.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (TK-01 to TK-08).

| Capability | Triosuite | SAP S/4HANA | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- |
| Task with due date, priority, status | `SysToDo` | — | `personal_tasks` | **Adopt (Algonova) + improve** | Optional time; one record for every module |
| Private tasks | `PrivateFlag` | — | No bypass | **Adopt (Algonova)** | Stated exception in support access (ADR-0009) |
| Shared tasks, links | Record link on notes | — | Shared with workstream members | **Improve** | Any record by record reference; named team |
| Given to others | Assigned users and groups | — | Assigned notification | **Adopt + improve** | Accept or decline; creator follows |
| Repeats | Reminder date only | — | Daily, weekdays, weekly, monthly | **Improve** | Working calendar; next also created when the date passes |
| Reminders | `ReminderDate` | — | Bell notices | **Adopt** | Through the notifications service |
| Module-created tasks | — | — | Three task tables | **Improve** | One `tasks.task` |
| Notes with reminder | `SysNotes` | — | — | **Leave** | Stays in collaboration |

*8 capabilities: adopted 3, improved 4, left out 1.*

## Mapping from earlier systems (for phase 04 migration)

| Earlier record | Algonova record |
| --- | --- |
| Tracker `personal_tasks` | `tasks.task`; private stays private; repeat fields to a repeat rule |
| Tracker CA `tasks` and engine `ws_tasks` | `tasks.task` linked to the job or project; never private |
| Tracker `notifications` | Not migrated; rebuilt by the notifications service |
