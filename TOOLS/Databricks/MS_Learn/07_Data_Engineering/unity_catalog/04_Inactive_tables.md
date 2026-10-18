---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unity_catalog/04_Inactive_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Unity Catalog with pipelines - Inactive tables

[← Use Hive metastore and Unity Catalog pipelines together](<03_Use_Hive_metastore_and_Unity_Catal.md>) · [Write tables to Unity Catalog from a pipeline →](<05_Write_tables_to_Unity_Catalog_from.md>) · section 4/9 of [Use Unity Catalog with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Configure Lakeflow pipelines with Unity Catalog: requirements, Unity Catalog and Hive metastore sources, permissions, lineage, and row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a pipeline is configured to persist data to Unity Catalog, the pipeline manages the refresh schedule and permissions of associated tables while the pipeline is active.

Tables can become inactive if their definition is removed from a pipeline. The next pipeline update marks the corresponding materialized view or streaming table entry as inactive.

If you change the pipeline’s default catalog or schema and do not use fully qualified table names in the pipeline source code, the next pipeline run creates the materialized view or streaming table in the new catalog or schema, and the previous materialized view or streaming table in the old location is marked as inactive.

You can still query inactive tables, but the pipeline no longer updates them. To clean up materialized views or streaming tables, explicitly `DROP` the table.

- You can recover dropped tables within 7 days by using the `UNDROP` command.
- To retain the legacy behavior where the materialized view or streaming table entry is removed from Unity Catalog on the next pipeline update, set the pipeline configuration `"pipelines.dropInactiveTables": "true"`. The actual data is retained for a period so that it can be recovered if deleted by mistake. The data can be recovered within 7 days by adding the materialized view or streaming table back into the pipeline definition.

### Delete a pipeline

When you delete a Unity Catalog pipeline that uses the default publishing mode, the associated materialized views, streaming tables, and views are retained by default. The retained tables can be queried but cannot be updated until moved into an active pipeline. See [Move tables between pipelines](<../move_table/_index.md>).

To determine whether a pipeline uses the default publishing mode, check the **Summary** field in the pipeline settings UI, or confirm that `effectivePublishingMode` is `DEFAULT_PUBLISHING_MODE` in the `GET /api/2.0/pipelines/{pipeline_id}` response.

In the UI, deleting a pipeline retains tables by default.

Note

This change applies only to Unity Catalog pipelines. Hive metastore pipelines are not affected.

To delete a pipeline and its tables together, set the `cascade` field to `true` in the API request.

```
DELETE /api/2.0/pipelines/{pipeline_id}?cascade=true
```

See [Delete a pipeline](https://docs.databricks.com/api/workspace/pipelines/delete) in the Databricks REST API documentation.
