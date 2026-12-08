# Workflow engine — provenance

The research record behind `algonova-erp/docs/design/core/workflow-engine.md`.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (WF-01 to WF-25). In short:

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Workflow per document type and start conditions | Per screen; start condition written in SQL | Scenario per document type; OR-of-AND conditions | Approval rules per document kind with a minimum amount | Tracker: fixed change-request flow | **Improve** | The scenario offers only safe condition fields; a visual builder; no SQL |
| Several workflows, ordered, with fallback | One per screen and company | Order list plus automatic-release fallback | Rules ordered by step | — | **Adopt (SAP)** | — |
| Versions and validity | Edited in place, which affects running approvals | Validity dates; scenario versions and upgrade | Approval bound to the plan hash | — | **Improve** | Immutable versions; running instances stay pinned to their version |
| Step types | Approval 369, Condition 63, Run procedure 81, Notification 4 | Typed steps | Sequential steps | — | **Adapt** | Adds Wait, Parallel group and Sub-workflow; "Action" runs a typed command, not SQL |
| Recipients | User 219, user query 240, general 57; manager; position | User, role, team and responsibility rules | Approver or owner | Tracker roles | **Improve** | Typed resolvers, previewed before publishing |
| Branching | Yes/no next step (322 steps) | Step skip conditions | — | — | **Adopt both** | — |
| Amount thresholds | Inside SQL | Per currency on the same step | Converted at the latest rate; a missing rate takes the strictest path | Native-currency rule | **Improve** | Threshold per currency as data, plus ERP4's strictest-path safety |
| Editable fields per step | 107 steps | Field control by status | — | Fill-once fields | **Adopt** | — |
| Actions | Approve, reject, return, pass, recall, swap, delegate, revoke, reverse | Claim, release, forward, decide with reasons, resubmit, substitute | Approve, reject | — | **Adopt + extend** | Triosuite's nine plus SAP's inbox actions plus "request information" |
| Outcome handling and events | Event procedures | Result per outcome | Posting only after approval | Event outbox | **Improve** | Configurable result per outcome; typed events |
| SLA and escalation | 8 SLAs | Deadline actions | Approval expiry | Reminders | **Adopt + extend** | Business-day calendar; computed deadlines |
| Cross workflows | 17; waits | Sub-scenarios | — | — | **Adopt** | — |
| Ad-hoc workflow on one document | — | Yes | — | — | **Adopt (SAP)** | — |
| Simulation | — | Simulate on a document | Dry run before apply | — | **Improve** | Path, recipients and deadlines for any chosen record |
| Pre-delivered templates | — | Read-only, copyable | — | — | **Adopt (SAP)** | — |
| Who may change workflows | Admin only | One configuration role | Changeset approval bound to hash, with expiry | Change requests | **Improve** | Authority by role and process; the change itself is approved |
| Segregation of duties | Lock on 9 screens | Exclude restricted agents | Nobody approves their own document | — | **Improve** | On by default everywhere; exceptions logged |
| AI agents | — | — | Never auto-approved | — | **Adopt (ERP4)** | — |
| Inbox, delegation, designer, monitoring | Inbox, delegation, designer | Inbox, substitution, admin monitor | Queue | Executive Intelligence KPIs | **Improve** | One inbox across channels; analytics in dashboards |
| Parity test | 202 workflows | — | — | — | **New** | — |

*25 capabilities:*
- *Adopted (as is or extended): 10*
- *Adapted: 2*
- *Improved: 11*
- *New: 1*
- *Left out: 1 (raw SQL in conditions, recipients and actions)*

