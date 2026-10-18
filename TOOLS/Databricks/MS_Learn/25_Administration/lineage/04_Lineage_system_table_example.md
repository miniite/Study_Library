---
id: "TOOLS/Databricks/MS_Learn/25_Administration/lineage/04_Lineage_system_table_example"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lineage system tables reference - Lineage system table example

[← Entity metadata reference](<03_Entity_metadata_reference.md>) · [Troubleshooting external table queries →](<05_Troubleshooting_external_table_que.md>) · section 4/6 of [Lineage system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how view and analyze the table lineage and column lineage system tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As an example of how lineage is recorded in system tables, here is an example query followed by the lineage records the query creates:

```sql
CREATE OR REPLACE TABLE car_features
AS SELECT *,  in1+in2 as premium_feature_set
FROM car_features_exterior
JOIN car_features_interior
USING(id, model);
```

The record in `system.access.table_lineage` would look like:

| `entity_type` | `entity_id` | `source_table_name` | `target_table_name` | `created_by` | `event_time` |
| --- | --- | --- | --- | --- | --- |
| `NOTEBOOK` | `27080565267` | `car_features_exterior` | `car_features` | `crampton@email.com` | `2023-01-25T16:19:58.908+0000` |
| `NOTEBOOK` | `27080565267` | `car_features_interior` | `car_features` | `crampton@email.com` | `2023-01-25T16:19:58.908+0000` |

The record in `system.access.column_lineage` would look like:

| `entity_type` | `entity_id` | `source_table_name` | `target_table_name` | `source_column_name` | `target_column_name` | `event_time` |
| --- | --- | --- | --- | --- | --- | --- |
| `NOTEBOOK` | `27080565267` | `car_features_interior` | `car_features` | `in1` | `premium_feature_set` | `2023-01-25T16:19:58.908+0000` |
| `NOTEBOOK` | `27080565267` | `car_features_interior` | `car_features` | `in2` | `premium_feature_set` | `2023-01-25T16:19:58.908+0000` |

Note

Not all lineage columns are shown in above example. For the full schema, see the above [lineage schema](#schema).
