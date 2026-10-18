---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/20_Workspace_level_events_Cloud_stora"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Cloud storage metadata events

[← Workspace-level events - Lakebase Postgres events](<19_Workspace_level_events_Lakebase_Po.md>) · [Workspace-level events - Ingestion events →](<21_Workspace_level_events_Ingestion_e.md>) · section 20/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to cloud storage metadata operations used by Auto Loader and file arrival triggers.

These events are logged under the `service_name` of `cloudStorageMetadata`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `listObjects` | A user or Auto Loader job fetches a paginated list of file changes (new, updated, or deleted files) from a cloud storage location or Unity Catalog volume. Clients use continuation tokens to incrementally fetch only files that changed since their last read. | - `uri`: Cloud storage path - `continuation_token`: Opaque pagination token from a previous response - `max_objects`: Maximum objects to return (default 1,000, capped at 10,000) - `include_updates`: Whether to include updated objects (not just newly created objects) - `include_deletes`: Whether to include deleted objects - `until_continuation_token`: Optional upper-bound token at which to stop reading - `omit_objects`: If true, returns only count without object details - `include_oldest_object_age`: Whether to include the age of the oldest listed object - `include_earliest_ingestion_time`: Whether to include the earliest ingestion timestamp - `workload_id`: Workload identifier - `caller_context_entries`: Caller-provided context IDs for observability (for example, `job_id`, `pipeline_id`, `run_id`) |
| `validateFileEventsPermissions` | Validates that credentials and cloud resources (queues, subscriptions) are properly configured for file event notifications on a cloud storage location. Called when a user enables managed file notifications for an external location in Unity Catalog. | - `url`: Cloud storage path to validate - `credential_name`: Name of the Unity Catalog storage credential to validate - `provided_sqs`: User-provided AWS SQS queue - `provided_aqs`: User-provided Azure Queue Storage - `provided_pubsub`: User-provided GCP Pub/Sub - `managed_sqs`: Azure Databricks-managed AWS SQS - `managed_aqs`: Azure Databricks-managed Azure Queue Storage - `managed_pubsub`: Azure Databricks-managed GCP Pub/Sub |
