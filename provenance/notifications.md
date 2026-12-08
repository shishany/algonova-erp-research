# Notifications — provenance

The research record behind `algonova-erp/docs/design/core/notifications.md`.

## Sources read

- **Triosuite:** `reference/triosuite/modules/development.md`: `Sys_MenuNotifications` (90: per screen, field, workflow step or SLA; `ConditionQuery` and `UserQuery` in SQL; in-app, email, SMS, web-service call; report attached with format and filter; email template; send from the user's own mailbox), `Sys_Batches` (16: scheduled runs with period, condition and data query, report, recipients, email and SMS), `Sys_EmailSettings` (SMTP host, user and password stored in the table, per user, group or position), `Sys_EmailTemplates` (12: one HTML body, report path). `setting.md`: `SysMenuNotificationTrans` (sent items with seen flag and date), `SysBatchTrans` / `SysBatchTransUsers` (batch runs per recipient), `SysNotificationIdentities` (274 mobile push tokens), `SysWebNotificationIdentities` (76 web push tokens). `workflows.json`: 68 workflow notification settings.
- **SAP S/4HANA:** `reference/sap/technology-and-extensibility.md`: alert settings, monitor email transmissions, manage output queues, application job templates; situation handling (`docs/sap-fiori-findings.md` §4: an alert carries a suggested action and a link to the record).
- **ERP4:** only what the architecture records (events published through an outbox). No ERP4 code was read.
- **Algonova repos:** Tracker `20261122000001_notifications.sql` (one row per person, kind and item with a unique key so nothing repeats; `notification_prefs`; morning email queued at 07:00 Riyadh with the person's due items, claimed and finished by a worker), `20261202000001_certificate_reminders.sql` (reminder days before expiry), `20261017000003_daily_reminders_cron.sql`; Executive Intelligence `app_notification` (bilingual message, kind, reference, read time) and `intel.notify` (only active members); NextComply `docs/ARCHITECTURE.md` (notification service for Teams and email, later WhatsApp Business; WhatsApp opt-in records; deadline warnings at 24 and 6 hours).

## Where each part came from

The full rows are in `../harvest-matrix.csv` (NT-01 to NT-15).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Notification rules on events | Per screen, field, step, SLA; SQL conditions and recipients | Alert settings | Outbox events | Triggers per kind (Tracker) | **Improve** | Rules subscribe to published events; condition builder and recipient resolvers instead of SQL |
| Scheduled notifications | Batches with period and query | Application jobs | — | Daily cron (Tracker) | **Adapt** | Schedule rules on the job service, with a business calendar |
| Daily digest | — | — | — | Morning email of due items (Tracker) | **Adopt (Tracker)** | One digest per person per day, in their language, from every module |
| Due-date reminders | — | — | — | Reminder days before expiry (Tracker); 24 h / 6 h warnings (NextComply) | **Adapt** | One rule type with offsets before and after any date field |
| Channels | In-app, email, SMS, push | In-app, email | — | Teams, email, later WhatsApp (NextComply) | **Adapt** | In-app, email, push, SMS and WhatsApp behind one channel adapter each |
| Bilingual templates | One HTML body | Email templates | — | Message in en and ar (EI) | **Improve** | Every template in both languages; sent in the recipient's language; placeholders respect field rights |
| Attach a document | Report attached with format | Output to email | — | — | **Adopt** | Attach a print template output, rendered for the recipient's rights |
| Preferences | — | Notification settings | — | Morning email on or off (Tracker) | **Improve** | Per category and channel; mandatory categories cannot be switched off |
| No duplicates | — | — | — | Unique person, kind, item (Tracker) | **Adopt (Tracker)** | Deduplication key per rule and record |
| Delivery queue and log | Sent items, batch runs | Email transmissions, output queues | Outbox | Claim and finish (Tracker) | **Adopt** | Message queue with status, retries, provider id and a monitor |
| Bell and read state | Seen flag | — | — | Unread count (EI, Tracker) | **Adopt** | Unread count, mark read, link to the record |
| Push tokens | Mobile and web tokens | — | — | — | **Adopt** | Device registrations ended on sign-out |
| Sender settings | SMTP password in a table; send as user | — | — | — | **Improve** | Sender identities per company; credentials in the secrets store; sending as a person left out |
| WhatsApp opt-in and templates | — | — | — | Opt-in records (NextComply) | **Adopt (NextComply)** | Opt-in recorded per person; approved templates only outside the reply window |
| Quiet hours | — | — | — | — | **New** | Riyadh time, Friday–Saturday weekend, quiet hours for SMS and WhatsApp except urgent |

*15 capabilities: adopted 7, adapted 3, improved 4, new 1.*
