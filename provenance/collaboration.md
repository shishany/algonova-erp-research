# Collaboration — provenance

The research record behind `algonova-erp/docs/design/core/collaboration.md`.

## Sources read

- **Triosuite:** `reference/triosuite/modules/setting.md`: `SysAttachments` (screen + record id, category, file in the database or on a path, URL link, password, soft delete), `SysNotes` (private flag, reminder date, completed, assigned users and groups, note type), `SysMenuComments` (threaded through `ParentCommentID`, soft delete), `SysMenuCommentLikes` (like and dislike), `SysMenuUserComments` (follow and unfollow per record, last comment, last view), `SysChatChannels` / `Members` / `Messages` (team chat), `SysEmails` (mailbox folders read into the system), `SysUsedRecords` (who has a record open), `TrioPublicLinks`. `development.md`: `Sys_AttachmentCategories` (7: save in database, default location, external account). Reference map rows "Collaboration" and "Drill-down and linked documents".
- **SAP S/4HANA:** attachment configuration and the attachment service per business object (`docs/sap-full-review.md`, technology and extensibility); correspondence and document management added as custom pages by the studied customer (`docs/sap-full-review.md`, custom developments). No comment threads or mentions in the reviewed material.
- **ERP4:** nothing specific to collaboration is recorded. No ERP4 code was read.
- **Algonova repos:** Tracker `client_files` and `job_documents` (private storage bucket, path per client and job; document checklist with states Required / Received / Not needed), `job_notes` (one free-text note per job), `storage_usage()` (free-plan watch); Executive Intelligence `20261126000100_collaboration.sql` (`inquiry` and `inquiry_message` threads anchored on a KPI or a record, `mention_ids` that grant read access to the thread, `watch`, member checks on every mention).

## Where each part came from

The full rows are in `../harvest-matrix.csv` (CO-01 to CO-14).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Attachments on any record | Screen + record id; file in DB or path | Attachment service per object | — | Private bucket, path per client (Tracker) | **Adopt + improve** | Files in private object storage behind an adapter; metadata row with checksum and scan status; never in the database |
| Attachment categories and storage rules | Categories with storage location | Attachment configuration | — | — | **Adapt** | Categories set allowed types, size limit, classification and retention; used by "require attachment" rules |
| Required-document checklist | — | — | — | Required / Received / Not needed (Tracker) | **Adopt (Tracker)** | Declared per record type; feeds rules and the portal |
| Attachment versions | One file, replaced | Versions in document management | — | — | **Improve** | A new upload adds a version; earlier versions stay readable |
| Notes with reminders | Private flag, reminder, assignees | Notes on documents | — | One note per job (Tracker) | **Adopt** | Private or shared; reminders through notifications; completion tracked |
| Threaded comments | Parent comment, soft delete | — | — | Inquiry threads (EI) | **Adapt** | One level of replies; edits kept in history; never deleted, only withdrawn |
| Reactions | Like and dislike | — | — | — | **Adapt** | One "acknowledge" reaction; dislike left out |
| Mentions | — | — | — | Mention grants thread access (EI) | **Improve** | A mention never widens access; mentioning someone who cannot open the record offers a share request instead |
| Following a record | Follow / unfollow, last view | — | — | Watch (EI) | **Adopt** | Creator, assignees, approvers and mentioned people follow automatically; unread marker per record |
| One activity timeline | Drill-down to notes and comments | — | — | — | **Adapt** | Collaboration items join the history timeline of the audit service |
| Presence | Who has the record open | Locks | — | — | **Adapt** | "Also viewing" indicator only; never a lock |
| Share link for outsiders | Public links | — | — | — | **Improve** | Time-limited, signed, scoped to one file or record view, logged |
| Email into a record | Mailbox folders read in | Correspondence pages | — | — | **Adapt (later)** | Address per record; the email becomes a comment with attachments; phase 08 |
| Team chat; password on a file | Chat channels; file password | — | — | — | **Leave** | Chat stays in the company's chat tool; file access follows rights and classification, not passwords |

*14 capabilities: adopted 4, adapted 6, improved 3, left out 1 (team chat and file passwords).*
