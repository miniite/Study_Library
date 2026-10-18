---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/76_Account_level_services_Clean_Rooms"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Account-level services - Clean Rooms events

[← Account-level services - OpenSharing events](<75_Account_level_services_OpenSharing.md>) · [Additional security monitoring events →](<77_Additional_security_monitoring_eve.md>) · section 76/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 76/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the account level. These events are related to [Clean Rooms](<../../10_Data_sharing/clean_rooms/_index.md>).

These events are logged under the `service_name` of `clean-room`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createCleanRoom` | A user in your Databricks account creates a new clean room using the UI or API. | - `clean_room_name` - `cloud_vendor` - `collaborators` - `metastore_id` - `region` - `workspace_id` |
| `createCleanRoomAsset` | A user in your account creates a clean room asset. | - `asset` - `clean_room_name` |
| `createCleanRoomAssetReview` | A user in your Databricks account creates a review for a clean room asset using the UI or API. Currently, only notebooks are reviewable. | - `clean_room_name` - `asset_full_name` - `notebook_review` - `asset_type` |
| `createCleanRoomAutoApprovalRule` | A user in your Databricks account creates an auto-approval rule for a clean room using the UI or API. The response includes a rule\_id that is referenced in the clean\_room\_events system table. | - `clean_room_name` - `auto_approval_rule` |
| `createCleanRoomOutputCatalog` | A user in your Databricks account creates an output table in a clean room using the UI or API. | - `clean_room_name` - `output_catalog_name` - `metastore_id` - `workspace_id` |
| `deleteCleanRoom` | A user in your Databricks account deletes a clean room using the UI or API. | - `clean_room_name` - `metastore_id` - `workspace_id` |
| `deleteCleanRoomAsset` | A user in your account deletes a clean room asset. | - `asset_full_name` - `asset_type` - `clean_room_name` |
| `deleteCleanRoomAutoApprovalRule` | A user in your Databricks account deletes an auto-approval rule for a clean room using the UI or API. | - `clean_room_name` - `rule_id` |
| `getCleanRoom` | A user in your account gets details about a clean room using the UI or API. | - `clean_room_name` - `metastore_id` - `workspace_id` |
| `getCleanRoomAsset` | A user in your account views details about a clean room's data asset using the UI. | - `asset_full_name` - `metastore_id` - `workspace_id` - `asset_type` - `clean_room_name` - `collaborator_global_metastore_id` |
| `listCleanRoomAssets` | A user gets a list of assets within a clean room. | - `clean_room_name` |
| `listCleanRoomAutoApprovalRules` | A user in your Databricks account lists auto-approval rules for a clean room using the UI or API. | - `clean_room_name` |
| `listCleanRoomNotebookTaskRuns` | A user gets a list of notebook task runs within a clean room. | - `clean_room_name` - `notebook_name` |
| `listCleanRooms` | A user gets a list of all clean rooms using the workspace UI or all clean rooms in the metastore using the API. | - `metastore_id` - `workspace_id` |
| `updateCleanRoom` | A user in your account updates a clean room's details or assets. | - `added_assets` - `clean_room_name` - `owner` - `metastore_id` - `workspace_id` - `updated_assets` - `removed_assets` |
| `updateCleanRoomAsset` | A user in your account updates a clean room asset. | - `asset` - `clean_room_name` |
