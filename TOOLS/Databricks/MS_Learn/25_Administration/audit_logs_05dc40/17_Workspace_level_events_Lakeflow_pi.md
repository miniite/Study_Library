---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/17_Workspace_level_events_Lakeflow_pi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Lakeflow pipelines events

[← Workspace-level events - Job events](<16_Workspace_level_events_Job_events.md>) · [Workspace-level events - Lakebase Provisioned events →](<18_Workspace_level_events_Lakebase_Pr.md>) · section 17/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>).

These events are logged under the `service_name` of `deltaPipelines`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `changePipelineAcls` | A user changes permissions on a pipeline. | - `aclPermissionSet` - `resourceId` - `shardName` - `targetUserId` |
| `create` | A user creates a declarative pipeline. | - `allow_duplicate_names` - `budget_policy_id` - `catalog` - `channel` - `clusters` - `configuration` - `continuous` - `data_sampling` - `dbr_version` - `deployment` - `development` - `dry_run` - `edition` - `email_notifications` - `event_log` - `event_log_spec` - `filters` - `gateway_definition` - `id` - `ingestion_definition` - `libraries` - `managed_definition` - `name` - `notifications` - `photon` - `pipeline_type` - `restart_window` - `run_as` - `schema` - `serverless` - `storage` - `tags` - `target` - `trigger` |
| `delete` | A user deletes a declarative pipeline. | - `cascade` - `pipeline_id` |
| `edit` | A user edits a declarative pipeline. | - `allow_duplicate_names` - `budget_policy_id` - `catalog` - `channel` - `clusters` - `configuration` - `continuous` - `data_sampling` - `dbr_version` - `deployment` - `development` - `edition` - `email_notifications` - `event_log` - `event_log_spec` - `expected_last_modified` - `filters` - `gateway_definition` - `id` - `ingestion_definition` - `libraries` - `managed_definition` - `name` - `notifications` - `photon` - `pipeline_id` - `pipeline_type` - `restart_window` - `run_as` - `schema` - `serverless` - `storage` - `tags` - `target` - `trigger` |
| `startUpdate` | A user restarts a declarative pipeline. | - `cause` - `development` - `explore_only` - `full_refresh` - `full_refresh_selection` - `idempotency_token` - `job_task` - `pipeline_id` - `refresh_selection` - `reset_checkpoint_selection` - `update_cause_details` - `usage_policy_id` - `validate_only` |
| `stop` | A user stops a declarative pipeline. | - `pipeline_id` |
