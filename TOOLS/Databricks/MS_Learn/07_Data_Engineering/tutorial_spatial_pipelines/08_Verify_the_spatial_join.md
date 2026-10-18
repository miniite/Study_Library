---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_spatial_pipelines/08_Verify_the_spatial_join"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build a geospatial pipeline with native spatial types - Verify the spatial join

[← Step 6: Create the warehouse arrivals table with a spatial join](<07_Step_6_Create_the_warehouse_arriva.md>) · [overview ↑](<_index.md>) · section 8/8 of [Tutorial: Build a geospatial pipeline with native spatial types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Build a geospatial Lakeflow pipeline that ingests GPS data, converts coordinates to native GEOMETRY types, and spatial-joins against warehouse geofences.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Confirm that the spatial join produced rows: points from the silver table that fall inside a geofence appear in `warehouse_arrivals`. Run one of the following in a notebook or SQL editor (use the same catalog and schema as your pipeline target).

**Count arrivals by warehouse (SQL):**

```sql
SELECT warehouse_name, COUNT(*) AS arrival_count
FROM warehouse_arrivals
GROUP BY warehouse_name
ORDER BY warehouse_name;
```

You should see non-zero counts for `Warehouse_A` and `Warehouse_B` (the sample GPS data overlaps both polygons). To inspect sample rows:

```sql
SELECT device_id, timestamp, warehouse_name
FROM warehouse_arrivals
ORDER BY timestamp DESC
LIMIT 10;
```

**Same checks in Python (notebook):**

```python
# Count by warehouse
display(spark.table("warehouse_arrivals").groupBy("warehouse_name").count().orderBy("warehouse_name"))

# Sample rows
display(spark.table("warehouse_arrivals").orderBy("timestamp", ascending=False).limit(10))
```

If you see rows in `warehouse_arrivals`, the `ST_Contains(boundary_geom, point_geom)` join is working correctly.

## Step 7: Schedule the pipeline (optional)

To keep the pipeline up to date as new GPS data lands in the volume, create a job to run the pipeline on a schedule.

1. At the top of the editor, choose the **Schedule** button.
2. If the **Schedules** dialog appears, choose **Add schedule**.
3. Optionally, give the job a name.
4. By default, the schedule runs once per day. You can accept this or set your own. Choosing **Advanced** lets you set a specific time; **More options** lets you add run notifications.
5. Select **Create** to apply the schedule.

See [Monitor Lakeflow Jobs](<../monitor/_index.md>) for more information about job runs.

## Additional resources

- [Spark Declarative Pipelines on Lakeflow](<../ldp.md>)
- [Pipeline concepts](<../concepts_e7919d/_index.md>)
- [Streaming tables](<../streaming_tables.md>)
- [Load data in pipelines](<../load/_index.md>)
- [`GEOMETRY` type](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geometry-type)
- [ST geospatial functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-st-geospatial-functions)
- [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/)
