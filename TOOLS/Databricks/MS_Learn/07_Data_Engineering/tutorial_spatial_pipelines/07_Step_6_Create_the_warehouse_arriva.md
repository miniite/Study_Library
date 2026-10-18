---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_spatial_pipelines/07_Step_6_Create_the_warehouse_arriva"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build a geospatial pipeline with native spatial types - Step 6: Create the warehouse arrivals table with a spatial join

[← Step 5: Create the warehouse geofences gold table](<06_Step_5_Create_the_warehouse_geofen.md>) · [Verify the spatial join →](<08_Verify_the_spatial_join.md>) · section 7/8 of [Tutorial: Build a geospatial pipeline with native spatial types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Build a geospatial Lakeflow pipeline that ingests GPS data, converts coordinates to native GEOMETRY types, and spatial-joins against warehouse geofences.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add a materialized view that joins the silver GPS points to the geofences using `ST_Contains(boundary_geom, point_geom)` to determine when a device is inside a warehouse polygon.

1. In the asset browser, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add**, then **Transformation**.
2. Set **Name** to `warehouse_arrivals`, choose **SQL** or **Python**, and click **Create**.
3. Paste the following code.

   ### SQL

   ```sql
   CREATE OR REPLACE MATERIALIZED VIEW warehouse_arrivals AS
   SELECT
     g.device_id,
     g.timestamp,
     w.warehouse_name
   FROM raw_gps_silver g
   JOIN warehouse_geofences_gold w
     ON ST_Contains(w.boundary_geom, g.point_geom)
   ```

   ### Python

   ```python
   from pyspark import pipelines as dp
   from pyspark.sql import functions as F

   @dp.table(name="warehouse_arrivals", comment="Devices that have entered a warehouse geofence")
   def warehouse_arrivals():
       g = spark.read.table("raw_gps_silver")
       w = spark.read.table("warehouse_geofences_gold")
       return (
           g.alias("g")
           .join(w.alias("w"), F.expr("ST_Contains(w.boundary_geom, g.point_geom)"))
           .select(
               F.col("g.device_id").alias("device_id"),
               F.col("g.timestamp").alias("timestamp"),
               F.col("w.warehouse_name").alias("warehouse_name"),
           )
       )
   ```
4. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) **Run file** or **Run pipeline**.

When the update completes, the pipeline graph shows all four datasets: `gps_bronze`, `raw_gps_silver`, `warehouse_geofences_gold`, and `warehouse_arrivals`.
