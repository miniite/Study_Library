---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/27_Workspace_level_events_Discover_Pa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Discover Page events

[← Workspace-level events - Domains events](<26_Workspace_level_events_Domains_eve.md>) · [Workspace-level events - Uniform Iceberg REST API events →](<28_Workspace_level_events_Uniform_Ice.md>) · section 27/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 27/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to the [Discover Page](<../../06_Data_guides/discover_page/_index.md>).

These events are logged under the `service_name` of `discover`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `getDiscoverPageDraft` | User retrieves the draft version of the Discover Page. | - `name` |
| `getDiscoverPagePublished` | User retrieves the published version of the Discover Page. | - `name` |
| `updateDiscoverPageDraft` | User updates the draft version of the Discover Page. | - `name` - `sections` |
| `updateDiscoverPagePublished` | User updates the published version of the Discover Page. | - `name` - `sections` |
