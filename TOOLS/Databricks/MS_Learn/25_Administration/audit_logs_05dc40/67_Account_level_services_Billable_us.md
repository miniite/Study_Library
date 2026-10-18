---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/67_Account_level_services_Billable_us"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Billable usage events

[← Account-level services - Account provisioning events](<66_Account_level_services_Account_pro.md>) · [Account-level services - Budget events →](<68_Account_level_services_Budget_even.md>) · section 67/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 67/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This service is unavailable through Azure diagnostic settings. Enable the [audit log system table](<../audit_logs.md>) to access these events.

These events are logged at the account level. This service includes events related to billable usage access in the account console.

These events are logged under the `service_name` of `accountBillableUsage`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `getAggregatedUsage` | User accessed aggregated billable usage (usage per day) for the account via the Usage Graph feature. | - `account_id` - `window_size` - `start_time` - `end_time` - `meter_name` - `workspace_ids_filter` |
| `getDetailedUsage` | User accessed detailed billable usage (usage for each cluster) for the account via the Usage Download feature. | - `account_id` - `start_month` - `end_month` - `with_pii` |
