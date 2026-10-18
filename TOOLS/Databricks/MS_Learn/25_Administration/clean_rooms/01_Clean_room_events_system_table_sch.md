---
id: "TOOLS/Databricks/MS_Learn/25_Administration/clean_rooms/01_Clean_room_events_system_table_sch"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Clean room events system table reference - Clean room events system table schema

[← overview](<_index.md>) · [Logged clean room events →](<02_Logged_clean_room_events.md>) · section 1/4 of [Clean room events system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - A reference guide for using the clean room system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The clean room events system table uses the following schema:

| Column name | Data type | Description | Example |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the Databricks account | `7af234db-66d7-4db3` `-bbf0-956098224879` |
| `metastore_id` | string | The ID of the UC metastore | `5a31ba44-bbf4-4174` `-bf33-e1fa078e6765` |
| `event_id` | string | The ID of the clean room event | `db52a413-7a0a-4d49` `-b742-7ae5f06bc4b2` |
| `clean_room_name` | string | Name of the clean room associated with the event | `market-analysis` |
| `central_clean_room_id` | string | The ID of central clean room | `e01b6a78-1336-47e1` `-b63d-3e49aa5b627` |
| `initiator_global_metastore_id` | string | Global metastore ID of the collaborator who initiated the event | `aws:us-west-2:ec22936d` `-cd29-4421-a88a-883fb356776a` |
| `event_time` | timestamp | Timestamp when the event took place | `2023-01-01T01:01:01.123` |
| `event_type` | string | The type of the event. See [Logged clean room events](#events). | `CLEAN_ROOM_CREATED` |
| `clean_room_created_metadata` | struct | The metadata of the event type `CLEAN_ROOM_CREATED` | `{` `"collaborators": [` `{"collaborator_global_metastore_id":`  `"aws:us-west-2:ec22936d-cd29-4421-a88a-883fb356776a"},` `{"collaborator_global_metastore_id":`  `"azure:westus:3be05a26-5a83-478c-8428-9ef9aa67b5d0"}]` `}` |
| `clean_room_deleted_metadata` | struct | The metadata of the event type `CLEAN_ROOM_DELETED` | `{` `"central_clean_room_id": "af0d4563-2267-412c-9d4a` `-8a59c4895c18"` `}` |
| `run_notebook_started_metadata` | struct | The metadata of the event type `RUN_NOTEBOOK_STARTED` | `{` `"notebook_name": "Market Analysis",` `"notebook_checksum": "7072696E7468656C6C6F776F7264",` `"run_id": "TaskRunId-634124444694206",` `"notebook_etag": "f2429adc02d548bacc11db6c8891ec2548d38b4798a80810fbc8be784af22931",` `"notebook_update_time": "2025-05-04T03:20:35.000Z"` `}` |
| `run_notebook_completed_metadata` | struct | The metadata of the event type `RUN_NOTEBOOK_COMPLETED` | See [Completed notebook run metadata](#notebook-metadata) |
| `run_jar_started_metadata` | struct | The metadata of the event type `RUN_JAR_STARTED` | `{` `"jar_analysis_name": "Market Analysis",` `"run_id": "TaskRunId-634124444694206",` `"jar_analysis_etag": "f2429adc02d548bacc11db6c8891ec2548d38b4798a80810fbc8be784af22931",` `"jar_analysis_update_time": "2025-05-04T03:20:35.000Z"` `}` |
| `run_jar_completed_metadata` | struct | The metadata of the event type `RUN_JAR_COMPLETED` | See [Completed JAR run metadata](#jar-metadata) |
| `clean_room_assets_updated_metadata` | struct | The metadata of the event type `CLEAN_ROOM_ASSETS_UPDATED` | `{` `"added_assets": [{` `"data_object_type": "TABLE",` `"name": "sales",` `"catalog": "demo"}],` `"updated_assets":[],` `"removed_assets": []` `}` |
| `asset_review_created_metadata` | struct | The metadata of the event type `ASSET_REVIEW_CREATED` | See [Clean room asset review events](#asset) |
| `output_schema_deleted_metadata` | struct | The metadata of the event type `OUTPUT_SCHEMA_DELETED` | `{` `"name": "output_schema_55555",` `"owner_global_metastore_id": "aws:us-west-2:555555-55...",` `"action": "DELETE",` `"expire_time": "2025-01-14T15:28:19.000Z"` `}` |
| `initiator_collaborator_alias` | string | Alias of the collaborator who initiated the event. For clean rooms created through the UI, the value is either `creator` or `collaborator`. For clean rooms created via API, they are the custom values specified on creation. | `creator` |
