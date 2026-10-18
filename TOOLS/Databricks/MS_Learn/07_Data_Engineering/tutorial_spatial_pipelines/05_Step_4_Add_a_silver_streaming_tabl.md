---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_spatial_pipelines/05_Step_4_Add_a_silver_streaming_tabl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build a geospatial pipeline with native spatial types - Step 4: Add a silver streaming table with geometry points

[← Step 3: Ingest GPS data into a bronze streaming table](<04_Step_3_Ingest_GPS_data_into_a_bron.md>) · [Step 5: Create the warehouse geofences gold table →](<06_Step_5_Create_the_warehouse_geofen.md>) · section 5/8 of [Tutorial: Build a geospatial pipeline with native spatial types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Build a geospatial Lakeflow pipeline that ingests GPS data, converts coordinates to native GEOMETRY types, and spatial-joins against warehouse geofences.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a streaming table that reads from the bronze table and adds a `GEOMETRY` column using `ST_Point(longitude, latitude)`.

1. In the asset browser, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add**, then **Transformation**.
2. Set **Name** to `raw_gps_silver`, choose **SQL** or **Python**, and click **Create**.
3. Paste the following code into the new file.

   ### SQL

   ```sql
   CREATE OR REFRESH STREAMING TABLE raw_gps_silver
   COMMENT "GPS pings with native geometry point for spatial joins";

   CREATE FLOW raw_gps_silver_flow AS
   INSERT INTO raw_gps_silver BY NAME
   SELECT
     device_id,
     timestamp,
     longitude,
     latitude,
     ST_Point(longitude, latitude) AS point_geom
   FROM STREAM(gps_bronze)
   ```

   ### Python

   ```python
   from pyspark import pipelines as dp
   from pyspark.sql import functions as F

   dp.create_streaming_table(
     name="raw_gps_silver",
     comment="GPS pings with native geometry point for spatial joins",
   )

   @dp.append_flow(target="raw_gps_silver", name="raw_gps_silver_flow")
   def raw_gps_silver_flow():
       return (
           spark.readStream.table("gps_bronze")
           .select(
               "device_id",
               "timestamp",
               "longitude",
               "latitude",
               F.expr("ST_Point(longitude, latitude)").alias("point_geom"),
           )
       )
   ```
4. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) **Run file** or **Run pipeline**.

The pipeline graph now shows `gps_bronze` and `raw_gps_silver`. Next, add the warehouse geofences as a materialized view.
