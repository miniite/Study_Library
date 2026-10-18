---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/68_Account_level_services_Budget_even"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Budget events

[← Account-level services - Billable usage events](<67_Account_level_services_Billable_us.md>) · [Account-level services - Serverless usage policy events →](<69_Account_level_services_Serverless.md>) · section 68/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 68/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This service is unavailable through Azure diagnostic settings. Enable the [audit log system table](<../audit_logs.md>) to access these events.

These events are logged at the account level and are related to [budgets](<../budgets/_index.md>).

These events are logged under the `service_name` of `budgets`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createBudget` | Account admin creates a budget. | - `budget.account_id` - `budget.budget_configuration_id` - `budget.display_name` - `budget.product_type` - `budget.workspace_id` - `budget.filter.workspace_id.operator` - `budget.filter.workspace_id.values` - `budget.filter.sku.operator` - `budget.filter.sku.values` - `budget.filter.tags.key` - `budget.filter.tags.value.operator` - `budget.filter.tags.value.values` - `budget.alert_configurations.time_period` - `budget.alert_configurations.trigger_type` - `budget.alert_configurations.quantity_type` - `budget.alert_configurations.quantity_threshold` - `budget.alert_configurations.scope_type` - `budget.alert_configurations.action_configurations.action_type` - `budget.alert_configurations.action_configurations.target` - `budget.alert_configurations.principal_overrides.principal_id` - `budget.alert_configurations.principal_overrides.override_threshold` |
| `updateBudget` | Account admin updates an existing budget. | - `budget_id` - `budget.account_id` - `budget.budget_configuration_id` - `budget.display_name` - `budget.product_type` - `budget.workspace_id` - `budget.filter.workspace_id.operator` - `budget.filter.workspace_id.values` - `budget.filter.sku.operator` - `budget.filter.sku.values` - `budget.filter.tags.key` - `budget.filter.tags.value.operator` - `budget.filter.tags.value.values` - `budget.alert_configurations.time_period` - `budget.alert_configurations.trigger_type` - `budget.alert_configurations.quantity_type` - `budget.alert_configurations.quantity_threshold` - `budget.alert_configurations.scope_type` - `budget.alert_configurations.action_configurations.action_type` - `budget.alert_configurations.action_configurations.target` - `budget.alert_configurations.principal_overrides.principal_id` - `budget.alert_configurations.principal_overrides.override_threshold` |
| `deleteBudget` | Account admin deletes a budget. | - `account_id` - `budget_id` |
