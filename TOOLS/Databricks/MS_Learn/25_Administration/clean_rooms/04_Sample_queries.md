---
id: "TOOLS/Databricks/MS_Learn/25_Administration/clean_rooms/04_Sample_queries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Clean room events system table reference - Sample queries

[← Clean room asset review events](<03_Clean_room_asset_review_events.md>) · [overview ↑](<_index.md>) · section 4/4 of [Clean room events system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - A reference guide for using the clean room system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sample queries help you gain insight into clean room activity in your account:

- [List all events from a specified clean room](#list-all-events-from-a-specified-clean-room)
- [List all events initiated by a specified collaborator](#list-all-events-initiated-by-a-specified-collaborator)
- [List all relevant collaborators of the clean rooms](#list-all-relevant-collaborators-of-the-clean-rooms)
- [List the slowest notebook runs](#list-the-slowest-notebook-runs)
- [Success run rate for every notebook](#success-run-rate-for-every-notebook)
- [List all the events where a specified table was added to clean rooms](#list-all-the-events-where-a-specified-table-was-added-to-clean-rooms)

### List all events from a specified clean room

Replace `:central_clean_room_id` with the central clean room ID, which can be found in the clean room's details panel next to **Central Id**.

```sql
SELECT
 event_time, initiator_global_metastore_id, event_type,
 CASE
   WHEN event_type = 'CLEAN_ROOM_CREATED' THEN to_json(clean_room_created_metadata)
   WHEN event_type = 'CLEAN_ROOM_DELETED' THEN to_json(clean_room_deleted_metadata)
   WHEN event_type = 'RUN_NOTEBOOK_STARTED' THEN to_json(run_notebook_started_metadata)
   WHEN event_type = 'RUN_NOTEBOOK_COMPLETED' THEN to_json(run_notebook_completed_metadata)
   WHEN event_type = 'RUN_JAR_STARTED' THEN to_json(run_jar_started_metadata)
   WHEN event_type = 'RUN_JAR_COMPLETED' THEN to_json(run_jar_completed_metadata)
   WHEN event_type = 'CLEAN_ROOM_ASSETS_UPDATED' THEN to_json(clean_room_assets_updated_metadata)
   WHEN event_type = 'OUTPUT_SCHEMA_DELETED' THEN to_json(output_schema_deleted_metadata)
   WHEN event_type = 'ASSET_REVIEW_CREATED' THEN to_json(asset_review_created_metadata)
   ELSE ""
 END AS event_metadata
 FROM system.access.clean_room_events
 WHERE central_clean_room_id = :central_clean_room_id
ORDER BY event_time DESC
```

### List all events initiated by a specified collaborator

For the `:initiator_global_metastore_id` parameter, enter the collaborator's global metastore ID, also known as the sharing identifier. For `:collaborator_alias`, enter the collaborator's alias. By default, the two possible aliases are `creator` for the creator of the clean room and `collaborator` for the other party.

```sql
SELECT
 clean_room_name, central_clean_room_id, event_type, event_time,
 CASE
   WHEN event_type = 'CLEAN_ROOM_CREATED' THEN to_json(clean_room_created_metadata)
   WHEN event_type = 'CLEAN_ROOM_DELETED' THEN to_json(clean_room_deleted_metadata)
   WHEN event_type = 'RUN_NOTEBOOK_STARTED' THEN to_json(run_notebook_started_metadata)
   WHEN event_type = 'RUN_NOTEBOOK_COMPLETED' THEN to_json(run_notebook_completed_metadata)
   WHEN event_type = 'RUN_JAR_STARTED' THEN to_json(run_jar_started_metadata)
   WHEN event_type = 'RUN_JAR_COMPLETED' THEN to_json(run_jar_completed_metadata)
   WHEN event_type = 'CLEAN_ROOM_ASSETS_UPDATED' THEN to_json(clean_room_assets_updated_metadata)
   WHEN event_type = 'OUTPUT_SCHEMA_DELETED' THEN to_json(output_schema_deleted_metadata)
   WHEN event_type = 'ASSET_REVIEW_CREATED' THEN to_json(asset_review_created_metadata)
   ELSE ""
 END AS event_metadata
 FROM system.access.clean_room_events
 WHERE initiator_global_metastore_id = :initiator_global_metastore_id AND (initiator_collaborator_alias = :collaborator_alias OR initiator_collaborator_alias IS NULL)
 ORDER BY clean_room_name, event_time DESC
```

### List all relevant collaborators of the clean rooms

```sql
SELECT DISTINCT explode(transform(clean_room_created_metadata.collaborators, x -> x.collaborator_global_metastore_id)) AS collaborator
FROM system.access.clean_room_events
WHERE event_type = 'CLEAN_ROOM_CREATED'
```

### List the slowest notebook runs

```sql
SELECT
 clean_room_name,
 run_notebook_completed_metadata.notebook_name AS notebook_name,
 run_notebook_completed_metadata.duration_in_seconds AS duration_in_seconds,
 run_notebook_completed_metadata.run_id AS run_id
FROM system.access.clean_room_events
WHERE event_type = 'RUN_NOTEBOOK_COMPLETED'
 AND run_notebook_completed_metadata.state = 'SUCCESS'
 AND run_notebook_completed_metadata.duration_in_seconds IS NOT NULL
ORDER BY duration_in_seconds DESC
```

### Success run rate for every notebook

```sql
SELECT
 clean_room_name,
 run_notebook_completed_metadata.notebook_name AS notebook_name,
 ROUND(COUNT(CASE WHEN run_notebook_completed_metadata.state = 'SUCCESS' THEN 1 END) * 1.0 / COUNT(*) * 100) AS success_rate
FROM system.access.clean_room_events
WHERE event_type = 'RUN_NOTEBOOK_COMPLETED'
GROUP BY clean_room_name, notebook_name
ORDER BY clean_room_name, notebook_name
```

### List all the events where a specified table was added to clean rooms

For the `:table_name_string` paramter, enter your specified table name.

```sql
SELECT
  clean_room_name,
  initiator_global_metastore_id,
  event_time,
  clean_room_assets_updated_metadata
FROM
  system.access.clean_room_events
WHERE
  event_type = 'CLEAN_ROOM_ASSETS_UPDATED'
  AND exists(
    clean_room_assets_updated_metadata.added_assets,
    item -> item.data_object_type = 'TABLE'
    AND item.name = :table_name_string
  )
ORDER BY
  clean_room_name,
  event_time DESC
```
