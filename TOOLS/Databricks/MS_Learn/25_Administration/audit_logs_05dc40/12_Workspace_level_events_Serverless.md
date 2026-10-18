---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/12_Workspace_level_events_Serverless"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Serverless compute events

[← Workspace-level events - Cluster policy events](<11_Workspace_level_events_Cluster_pol.md>) · [Workspace-level events - Chat events in Genie One →](<13_Workspace_level_events_Chat_events.md>) · section 12/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to managing [serverless compute resources](<../../18_Compute/manage_serverless_compute.md>).

These events are logged under the `service_name` of `serverlessCompute`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createServerlessCompute` | A user created a serverless compute resource. | - `serverless_compute` |
| `getServerlessCompute` | A user retrieved a serverless compute resource's details. | - `serverless_compute_id` |
| `updateServerlessCompute` | A user updated a serverless compute resource. | - `serverless_compute` |
| `deleteServerlessCompute` | A user deleted a serverless compute resource. | - `serverless_compute_id` |
| `listServerlessComputes` | A user got the list of serverless compute resources in the workspace. | none |
| `changeServerlessComputeAcl` | A workspace admin changed permissions for a serverless compute resource. | none |
