# Reporting and KPIs — provenance

The research record behind `algonova-erp/docs/design/core/reporting-and-kpis.md`.

## Sources read

- **Triosuite:** `docs/triosuite-reference-map.md` (601 printed reports in Crystal Reports; 84 dashboards, 29 dashboard templates, 27 indicators); `reference/triosuite/modules/setting.md`: `SysDashboards` (chart from a query or procedure, value and group-by fields, linked screen), `SysDashboardTemplates` / `Details` (assigned to user groups, users, organisation units and job roles; position and size), `SysDashboardUsers`, `SysIndicators` / `SysIndicatorDetails` (traffic-light ranges in `float`), `SysUserPrintLog` (print count per user and record); `development.md`: `Sys_ReportFilters` (58: and/or, field, operator, value); `accounting.md`: `LedgerFinancialStatementReportDefinitions` / `Rows` / `Columns` (financial statement layouts).
- **SAP S/4HANA:** `reference/sap/technology-and-extensibility.md`: maintain form templates, manage output queues, maintain print queues, custom analytical queries, custom CDS views (data sources, joins, filters, elements), situation scenarios and monitor situations; `docs/sap-fiori-findings.md` §3–4 (overview pages with KPI cards per role; analytical KPI apps such as days sales outstanding; alerts with a suggested action); `docs/sap-full-review.md` (procurement print form edited by the company; inventory analytics with stock alerts).
- **ERP4:** nothing specific is recorded. No ERP4 code was read.
- **Algonova repos:** Executive Intelligence `packages/kpi` and `supabase/migrations`: `kpi_definitions` (id, bilingual name, module, unit, direction, formula text in both languages, inputs, grain, default target, warning and critical thresholds, value and drill functions), `kpi.filter_ctx` (company, period, comparison with prior period, prior year or target, dimension filters), `kpi.drill_row`, KPI functions that run with the caller's own row-level security, `alert_rule` / `alert_event` (severity, scope, converted to an action item), `action_item`, `watch` (threshold per KPI), `inquiry` and `data_request` anchored on a KPI, `chart_annotation`, `period_signoff`, `saved_view`, `board_widget`, the `data_stale` alert; ops and sales reports migrations.

## Where each part came from

The full rows are in `../harvest-matrix.csv` (RK-01 to RK-18).

| Capability | Triosuite | SAP S/4HANA | ERP4 | Algonova repos | **Decision** | **What we improved** |
| --- | --- | --- | --- | --- | --- | --- |
| Print templates per document | 601 Crystal layouts | Form templates edited by the company | — | — | **Improve** | HTML templates rendered to PDF; both languages; brand tokens; company changes through approved change sets |
| Which template goes where | Report per screen | Output determination and queues | — | — | **Adapt** | Output rules by document type, party language and channel (print, email, portal, WhatsApp) |
| Print log and copy marking | Print count per user and record | Print queues | — | — | **Adopt** | First print of a legal document is the original; later prints marked "copy"; every print logged |
| Report definitions | Report filters (and/or) | Custom analytical queries | — | Fixed ops and sales reports (EI) | **Improve** | A report is a saved query on a published data source with parameters, grouping and totals; no SQL by users |
| Data sources for reporting | Queries and procedures | Custom views | — | KPI functions under the caller's RLS (EI) | **Adapt** | Each module publishes reporting views that run with the reader's RLS and field rights |
| KPI registry | Indicators (float ranges) | Analytical KPI apps | — | `kpi_definitions` (EI) | **Adopt (EI)** | Registry in code; companies override targets and thresholds as dated configuration |
| Filter context and comparison | — | — | — | `filter_ctx`: prior period, prior year, target (EI) | **Adopt (EI)** | Same context for every card, report and alert |
| Drill-down to records | Drill-down | Navigation to the object | — | `drill_row` (EI) | **Adopt** | Every KPI value opens the records behind it, under the reader's rights |
| Dashboards per role | Templates assigned to groups and roles | Overview pages with cards | — | Workspaces and board widgets (EI) | **Adapt** | Overview pages of the screen engine; delivered per role; personal arrangement |
| Alerts with a next step | Traffic lights | Situations with suggested action | — | Alert rules and events; convert to action (EI) | **Adopt (EI) + improve** | Each alert carries a suggested action and can become an action item; routed through notifications |
| Watching a KPI | — | — | — | Watch with threshold (EI) | **Adopt (EI)** | Personal thresholds, checked on refresh |
| Questions on a figure | — | — | — | Inquiries and data requests (EI) | **Adopt (EI)** | Anchored on a KPI value; threads use the collaboration service |
| Notes on a chart; period sign-off | — | — | — | Chart annotations; period sign-off (EI) | **Adopt (EI)** | Kept per company and period |
| Scheduled report delivery | Batches with report and email | Application jobs | — | Morning email (Tracker) | **Adapt** | Report subscriptions on the job service; delivered by notifications |
| Exports | Export formats per screen | Export from lists | — | — | **Adopt** | Excel, CSV, PDF; permission-checked, field rights applied, logged |
| Amounts in several currencies | Single currency | Currency conversion in queries | — | SAR only (EI) | **Improve** | KPI per currency, or in a reporting currency with dated rates and the rate date shown |
| Data freshness | — | — | — | `data_stale` alert (EI) | **Adopt (EI)** | Each card shows its data time; stale sources raise an alert |
| Financial statement layouts | Row and column definitions | Financial statement versions | — | — | **Leave (to finance)** | Specified with the ledger in phase 05 |

*18 capabilities: adopted 10, adapted 4, improved 3, left to finance 1.*
