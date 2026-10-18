---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/55_Workspace_level_events_Marketplace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Marketplace consumer events

[← Workspace-level events - Databricks Apps events](<54_Workspace_level_events_Databricks.md>) · [Workspace-level events - Marketplace provider events →](<56_Workspace_level_events_Marketplace.md>) · section 55/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 55/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to consumer actions in Databricks Marketplace.

These events are logged under the `service_name` of `marketplaceConsumer`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `getDataProduct` | A user gets access to a data product through the Databricks Marketplace. | - `listing_id` - `listing_name` - `share_name` - `catalog_name` - `request_context`: Array of information about the account and metastore that got access to the data product |
| `requestDataProduct` | A user requests access to a data product that requires provider approval. | - `listing_id` - `listing_name` - `catalog_name` - `request_context`: Array of information about the account and metastore requesting access to the data product |
