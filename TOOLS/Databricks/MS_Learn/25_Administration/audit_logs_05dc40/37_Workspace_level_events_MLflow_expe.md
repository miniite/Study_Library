---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/37_Workspace_level_events_MLflow_expe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - MLflow experiment events

[← Workspace-level events - Supervisor Agent events](<36_Workspace_level_events_Supervisor.md>) · [Workspace-level events - MLflow artifacts with ACL events →](<38_Workspace_level_events_MLflow_arti.md>) · section 37/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 37/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [MLflow experiments](<../../15_Machine_learning/experiments/_index.md>).

These events are logged under the `service_name` of `mlflowExperiment`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createMlflowExperiment` | A user creates an MLflow experiment. | - `experimentId` - `path` - `experimentName` |
| `deleteMlflowExperiment` | A user deletes an MLflow experiment. | - `experimentId` - `path` - `experimentName` |
| `moveMlflowExperiment` | A user moves an MLflow experiment. | - `newPath` - `experimentId` - `oldPath` |
| `restoreMlflowExperiment` | A user restores an MLflow experiment. | - `experimentId` - `path` - `experimentName` |
| `renameMlflowExperimentEvent` | A user renames an MLflow experiment. | - `oldName` - `newName` - `experimentId` - `parentPath` |
