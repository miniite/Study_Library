---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/69_Account_level_services_Serverless"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Serverless usage policy events

[← Account-level services - Budget events](<68_Account_level_services_Budget_even.md>) · [Account-level services - Tag policy events →](<70_Account_level_services_Tag_policy.md>) · section 69/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 69/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the account level and are related to serverless usage policies. See [Attribute usage with serverless usage policies](<../budget_policies.md>).

These events are logged under the `service_name` of `budgetPolicyCentral`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createBudgetPolicy` | Workspace admin or billing admin creates a serverless usage policy. The new `policy_id` is logged in the `response` column. | - `policy_name` |
| `updateBudgetPolicy` | Workspace admin, billing admin, or policy manager updates a serverless usage policy. | - `policy.policy_id` - `policy.policy_name` |
| `deleteBudgetPolicy` | Workspace admin, billing admin, or policy manager deletes a serverless usage policy. | - `policy_id` |
