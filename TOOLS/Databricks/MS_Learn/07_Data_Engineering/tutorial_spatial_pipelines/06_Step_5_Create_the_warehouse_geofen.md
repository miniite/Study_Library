---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_spatial_pipelines/06_Step_5_Create_the_warehouse_geofen"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build a geospatial pipeline with native spatial types - Step 5: Create the warehouse geofences gold table

[← Step 4: Add a silver streaming table with geometry points](<05_Step_4_Add_a_silver_streaming_tabl.md>) · [Step 6: Create the warehouse arrivals table with a spatial join →](<07_Step_6_Create_the_warehouse_arriva.md>) · section 6/8 of [Tutorial: Build a geospatial pipeline with native spatial types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Build a geospatial Lakeflow pipeline that ingests GPS data, converts coordinates to native GEOMETRY types, and spatial-joins against warehouse geofences.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a materialized view that reads the geofences from the volume and converts the WKT column to a `GEOMETRY` column using `ST_GeomFromWKT`.

1. In the asset browser, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add**, then **Transformation**.
2. Set **Name** to `warehouse_geofences_gold`, choose **SQL** or **Python**, and click **Create**.
3. Paste the following code. Replace `<catalog>` and `<schema>` with your default catalog and schema.

   ### SQL

   ```sql
   CREATE OR REPLACE MATERIALIZED VIEW warehouse_geofences_gold AS
   SELECT
     warehouse_name,
     ST_GeomFromWKT(boundary_wkt) AS boundary_geom
   FROM read_files(
     "/Volumes/<catalog>/<schema>/raw_data/geofences",
     format => "json"
   )
   ```

   ### Python

   ```python
   from pyspark import pipelines as dp
   from pyspark.sql import functions as F

   path = "/Volumes/<catalog>/<schema>/raw_data/geofences"

   @dp.table(name="warehouse_geofences_gold", comment="Warehouse geofence polygons as geometry")
   def warehouse_geofences_gold():
       return (
           spark.read.format("json").load(path).select(
               "warehouse_name",
               F.expr("ST_GeomFromWKT(boundary_wkt)").alias("boundary_geom"),
           )
       )
   ```
4. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) **Run file** or **Run pipeline**.

The pipeline now includes the geofences table. Next, add the spatial join to compute warehouse arrivals.
