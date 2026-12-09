# Security and roles — provenance

The research record behind `algonova-erp/docs/design/core/security-and-roles.md`.

## Sources read

- **Triosuite:** `reference/triosuite/modules/setting.md`: `SysUser` (user type, admin, developer and inquiry flags, allowed dates and hours, mobile access), `SysUserGroups` 18, `SysUserGroupMenus` (view, edit, insert, delete and a row filter query per role and screen), `SysUserGroupMenuFields` (view and edit per field, each with a query), `SysUserCompanies`, `Sys_UserCompanyBranches`, `SysUserAssociates` (acting for another user for a period), `SysAPIUsers` and `SysAPIs` (per-API users, IP limits, logs), `SysOtpLogs`, `TrioUserDevices`.
- **SAP S/4HANA:** `docs/sap-fiori-findings.md` (business-role spaces; restricted agents); `docs/sap-full-review.md` (read-access logging for sensitive fields); `reference/sap/technology-and-extensibility.md` (Display / Manage Security Audit Log). Business roles built from catalogues and restricted by organisational values are general S/4HANA knowledge, confirmable in SAP's public documentation.
- **ERP4:** only what the architecture harvest map records (agents act under their own identity on behalf of a user; nobody approves what they created). No ERP4 code was read.
- **Algonova repos:** Executive Intelligence `20261116000200_permission_model.sql` (global permission catalogue with bilingual names and a "sensitive" flag; roles configurable per tenant from a default template; authorisation reads permissions, never role names; membership with row scope: all, own, assigned projects, department) and `20261116000100_identity.sql` (`has_perm`, `auth_org_ids`); Tracker `20261017000001_init.sql` (RLS on every table, restrictive policy requiring a two-factor session, admin / staff / client roles, client portal rows) and `20261123000001_access_lockdown.sql`.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (SR-01 to SR-15).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Roles and permissions | 18 user groups; rights per screen | Business roles from catalogues | — | Permission catalogue; roles configurable; code reads permissions only | **Adopt (EI) + extend** | One catalogue covering screens, actions and data; delivered role templates are read-only and copyable |
| Rights per screen | View, edit, insert, delete | Catalogue grants apps | — | read / write per hub | **Adapt** | view, create, edit, deactivate, export, print per entity |
| Row scope | Row filter as SQL per role and screen | Restrictions by company code, plant, purchasing group | — | Scope: all, own, assigned, department | **Improve** | Typed scopes (company, branch, department, own, assigned, team, value list) instead of SQL |
| Field rights | View and edit per field with a query | Field control | — | Sensitive permissions (compensation, cost rates) | **Adopt + improve** | Hidden or read-only per role; hidden fields are never sent by the API |
| Companies and branches a user may use | User companies and branches | Organisational restrictions | — | Memberships per organisation | **Adopt** | Membership per company with roles and scope; one current company per session |
| Enforcement in the database | Application only | Application server | Checked in every command | RLS on every table | **Adopt (Tracker + ERP4)** | Command check plus RLS, both required |
| Two-factor sign-in | OTP log | — | — | Restrictive policy requiring a two-factor session | **Adopt (Tracker)** | Required for staff and administrators |
| Allowed hours, dates and devices | Start and end date and time; mobile access | — | — | — | **Adopt** | Optional per user |
| Acting for another user | User associates with dates | Substitution | — | — | **Adapt** | Handled by workflow substitution and delegated permissions, both dated and logged |
| Portal users | Customer, vendor, student portals as apps | — | — | Client portal users tied to one client | **Adopt** | Portal user tied to one party; sees only that party's rows |
| API clients | API users with IP limits and logs | Communication users | API keys | — | **Adopt + improve** | Scoped keys, expiry, IP allow-list, rotation, logs |
| AI agents | — | — | Own identity, on behalf of a user; never approve | — | **Adopt (ERP4)** | Agent identities with a permission ceiling |
| Segregation of duties | Created-user lock on 9 screens | Restricted agents | Nobody approves what they created | — | **Improve** | Conflict rules checked when roles are assigned, plus the workflow rule |
| Sensitive read logging | — | Read-access logging | — | — | **Adopt (SAP)** | Viewing a field marked sensitive is logged (PDPL) |
| Support access to a client company | — | — | — | Designated platform owner | **New** | Time-limited support grant, approved by the client, fully logged |

*15 capabilities: adopted 10, adapted 2, improved 2, new 1.*

### Addition of 9 December 2026: *Business lines* row scope (SR-16)

ADR-0008 adds a typed row scope, *Business lines*, to §3.2. Sources: Tracker workstream membership (what a team sees follows its workstream, Tracker 21B1); Executive Intelligence `business_unit`; SAP restrictions by organisational values such as segment. Decision **Adopt (Algonova)**. Improvement: a typed scope instead of a filter written per screen; it combines with *Own*, *Team* and *Assigned*, and rows without a business line are invisible through it. ADR-0009 adds the private-task exception to §4.5 (TK-02).
