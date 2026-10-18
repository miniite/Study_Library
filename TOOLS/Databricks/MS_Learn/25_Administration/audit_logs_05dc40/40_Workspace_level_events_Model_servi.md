---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/40_Workspace_level_events_Model_servi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Model serving events

[← Workspace-level events - MLflow model registry events](<39_Workspace_level_events_MLflow_mode.md>) · [Workspace-level events - Feature store events →](<41_Workspace_level_events_Feature_sto.md>) · section 40/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 40/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [model serving](<../../15_Machine_learning/model_serving/_index.md>).

These events are logged under the `service_name` of `serverlessRealTimeInference`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `cancelUpdateServingEndpoint` | User cancels an in-progress update of a model serving endpoint. | - `name` |
| `changeInferenceEndpointAcl` | User updates permissions for an inference endpoint. | - `shardName` - `targetUserId` - `resourceId` - `aclPermissionSet` |
| `createServingEndpoint` | User creates a model serving endpoint. | - `name` - `config` |
| `deleteServingEndpoint` | User deletes a model serving endpoint. | - `name` |
| `getQuerySchemaPreview` | Users makes a call to get the query schema preview. | - `endpoint_name` |
| `patchInferenceEndpointUsagePolicy` | User updates the usage policy of a serving endpoint. | - `name` |
| `putInferenceEndpointAiGateway` | User updates the AI Gateway configuration for a serving endpoint, including rate limits, guardrails, inference tables, fallbacks, and usage tracking. | - `name` - `ai_gateway_config` |
| `startServingEndpoint` | User starts a model serving endpoint. | - `name` |
| `stopServingEndpoint` | User stops a model serving endpoint. | - `name` |
| `updateServingEndpoint` | User updates a model serving endpoint. | - `name` - `served_models` - `traffic_config` |
