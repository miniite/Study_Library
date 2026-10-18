---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/56_Workspace_level_events_Marketplace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Marketplace provider events

[← Workspace-level events - Marketplace consumer events](<55_Workspace_level_events_Marketplace.md>) · [Workspace-level events - Webhook events →](<57_Workspace_level_events_Webhook_eve.md>) · section 56/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 56/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This service is unavailable through Azure diagnostic settings. Enable the [audit log system table](<../audit_logs.md>) to access these events.

These events are logged at the workspace level. This service includes events related to provider actions in Databricks Marketplace.

These events are logged under the `service_name` of `marketplaceProvider`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createListing` | A metastore admin creates a listing in their provider profile. | - `listing`: Array of details about the listing - `request_context`: Array of information about the provider's account and metastore |
| `updateListing` | A metastore admin makes an update to a listing in their provider profile. | - `id` - `listing`: Array of details about the listing - `request_context`: Array of information about the provider's account and metastore |
| `deleteListing` | A metastore admin deletes a listing in their provider profile. | - `id` - `request_context`: Array of details about the provider's account and metastore |
| `updateConsumerRequestStatus` | A metastore admins approves or denies a data product request. | - `listing_id` - `request_id` - `status` - `reason` - `share`: Array of information about the share - `request_context`: Array of information about the provider's account and metastore |
| `createProviderProfile` | A metastore admin creates a provider profile. | - `provider`: Array of information about the provider - `request_context`: Array of information about the provider's account and metastore |
| `updateProviderProfile` | A metastore admin makes an update to their provider profile. | - `id` - `provider`: Array of information about the provider - `request_context`: Array of information about the provider's account and metastore |
| `deleteProviderProfile` | A metastore admin deletes their provider profile. | - `id` - `request_context`: Array of information about the provider's account and metastore |
| `uploadFile` | A provider uploads a file to their provider profile. | - `request_context`: Array of information about the provider's account and metastore - `marketplace_file_type` - `display_name` - `mime_type` - `file_parent`: Array of file parent details |
| `deleteFile` | A provider deletes a file from their provider profile. | - `file_id` - `request_context`: Array of information about the provider's account and metastore |
