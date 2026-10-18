---
id: "TOOLS/Databricks/MS_Learn/25_Administration/clean_rooms/02_Logged_clean_room_events"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Clean room events system table reference - Logged clean room events

[← Clean room events system table schema](<01_Clean_room_events_system_table_sch.md>) · [Clean room asset review events →](<03_Clean_room_asset_review_events.md>) · section 2/4 of [Clean room events system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - A reference guide for using the clean room system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This system table logs the following events:

- `CLEAN_ROOM_CREATED`: User creates a new clean room.
- `CLEAN_ROOM_DELETED`: User deletes a clean room.
- `RUN_NOTEBOOK_STARTED`: User initiates a notebook run in a clean room.
- `RUN_NOTEBOOK_COMPLETED`: A notebook run is completed. Check the `run_notebook_completed_metadata` to see if the run was successful or not.
- `RUN_JAR_STARTED`: User initiates a JAR analysis run in a clean room.
- `RUN_JAR_COMPLETED`: A JAR analysis run is completed. Check the `run_jar_completed_metadata` to see if the run was successful or not.
- `CLEAN_ROOM_ASSETS_UPDATED`: A clean room's assets are updated. This could be adding, updating, or deleting assets.
- `OUTPUT_SCHEMA_DELETED`: An output schema expires and is deleted. The `initiator_global_metastore_id` for this event type is always `system` because the deletion occurs when the output schema expires.
- `ASSET_REVIEW_CREATED`: User reviews a clean room asset. This can include system-generated reviews on behalf of the user.

To prevent duplicate records, only one record is emitted for each event in clean rooms where the collaborators belong to the same metastore. For clean rooms where collaborators belong to separate metastores, unique records are emitted for each collaborator.

Assets in `clean_room_assets_updated_metadata` include an analysis metadata struct that depends on the asset's `data_object_type`: `NOTEBOOK_FILE` assets carry a `notebook_metadata` struct, and `JAR_ANALYSIS` assets carry a `jar_metadata` struct.

### Completed notebook run metadata schema

The `run_notebook_completed_metadata` column contains metadata information for `RUN_NOTEBOOK_COMPLETED` events. If an [output table](<../../10_Data_sharing/output_tables/_index.md>) was created by the notebook run, the information is logged using the `output_schema` struct. If the run wrote to a shared output schema, that information is logged using the `shared_output_schema` struct, which is visible to both collaborators.

The `run_notebook_completed_metadata` column uses the following schema:

```
notebook_name: "example_notebook"
run_id: "TaskRunId-55555129818570"
state: "SUCCESS"
duration_in_seconds: 120
output_schema:
  name: "output_schema_123450129818570"
  owner_global_metastore_id: "aws:us-west-2:55555e-55bc-55a5-55ab-555d5ec16013"
  action: "CREATE"
  expire_time: "2025-01-14T15:28:19.000Z"
  assets_added:
    0:
    name: "important_data"
    data_object_type: "TABLE"
shared_output_schema:
  name: "shared_output_schema_123450129818570"
  owner_global_metastore_id: "aws:us-west-2:55555e-55bc-55a5-55ab-555d5ec16013"
  action: "CREATE"
  expire_time: "2025-01-14T15:28:19.000Z"
  assets_added:
    0:
    name: "shared_data"
    data_object_type: "TABLE"
```

### Completed JAR run metadata schema

The `run_jar_completed_metadata` column contains metadata information for `RUN_JAR_COMPLETED` events, which are emitted when a clean room analysis runs as a JAR task instead of a notebook. As with notebook runs, output tables are logged in the `output_schema` struct and shared output schemas in the `shared_output_schema` struct.

The `run_jar_completed_metadata` column uses the following schema:

```
jar_analysis_name: "example_analysis"
run_id: "TaskRunId-55555129818570"
state: "SUCCESS"
duration_in_seconds: 120
output_schema:
  name: "output_schema_123450129818570"
  owner_global_metastore_id: "aws:us-west-2:55555e-55bc-55a5-55ab-555d5ec16013"
  action: "CREATE"
  expire_time: "2025-01-14T15:28:19.000Z"
  assets_added:
    0:
    name: "important_data"
    data_object_type: "TABLE"
shared_output_schema:
  name: "shared_output_schema_123450129818570"
  owner_global_metastore_id: "aws:us-west-2:55555e-55bc-55a5-55ab-555d5ec16013"
  action: "CREATE"
  expire_time: "2025-01-14T15:28:19.000Z"
  assets_added:
    0:
    name: "shared_data"
    data_object_type: "TABLE"
```
