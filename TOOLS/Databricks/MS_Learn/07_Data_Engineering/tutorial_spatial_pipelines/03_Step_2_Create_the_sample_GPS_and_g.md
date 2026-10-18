---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_spatial_pipelines/03_Step_2_Create_the_sample_GPS_and_g"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build a geospatial pipeline with native spatial types - Step 2: Create the sample GPS and geofence data

[← Step 1: Create a pipeline](<02_Step_1_Create_a_pipeline.md>) · [Step 3: Ingest GPS data into a bronze streaming table →](<04_Step_3_Ingest_GPS_data_into_a_bron.md>) · section 3/8 of [Tutorial: Build a geospatial pipeline with native spatial types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Build a geospatial Lakeflow pipeline that ingests GPS data, converts coordinates to native GEOMETRY types, and spatial-joins against warehouse geofences.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This step generates sample data in a volume: raw GPS pings (JSON) and warehouse geofences (JSON with WKT polygons). The GPS points are generated in a bounding box that overlaps the two warehouse polygons, so the spatial join in a later step will return arrival rows. You can skip this step if you already have your own data in a volume or table.

1. In the Lakeflow Pipelines Editor, in the asset browser, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add**, then **Exploration**.
2. Set **Name** to `Setup spatial data`, choose **Python**, and leave the default destination folder.
3. Click **Create**.
4. In the new notebook, paste the following code. Replace `<catalog>` and `<schema>` with the default catalog and schema you set in Step 1.

   **Use the following code in the notebook to generate GPS and geofence data.**

   ```python
   from pyspark.sql import functions as F

   catalog = "<catalog>"   # for example, "main"
   schema = "<schema>"    # for example, "default"

   spark.sql(f"USE CATALOG `{catalog}`")
   spark.sql(f"USE SCHEMA `{schema}`")
   spark.sql(f"CREATE VOLUME IF NOT EXISTS `{catalog}`.`{schema}`.`raw_data`")
   volume_base = f"/Volumes/{catalog}/{schema}/raw_data"

   # GPS: 5000 rows in a box that overlaps both warehouse geofences (LA area)
   gps_path = f"{volume_base}/gps"
   df_gps = (
       spark.range(0, 5000)
       .repartition(10)
       .select(
           F.format_string("device_%d", F.col("id").cast("long")).alias("device_id"),
           F.current_timestamp().alias("timestamp"),
           (-118.3 + F.rand() * 0.2).alias("longitude"),   # -118.3 to -118.1
           (34.0 + F.rand() * 0.2).alias("latitude"),     # 34.0 to 34.2
       )
   )
   df_gps.write.format("json").mode("overwrite").save(gps_path)
   print(f"Wrote 5000 GPS rows to {gps_path}")

   # Geofences: two warehouse polygons (WKT) in the same region
   geofences_path = f"{volume_base}/geofences"
   geofences_data = [
       ("Warehouse_A", "POLYGON ((-118.35 34.02, -118.25 34.02, -118.25 34.08, -118.35 34.08, -118.35 34.02))"),
       ("Warehouse_B", "POLYGON ((-118.20 34.05, -118.12 34.05, -118.12 34.12, -118.20 34.12, -118.20 34.05))"),
   ]
   df_geo = spark.createDataFrame(geofences_data, ["warehouse_name", "boundary_wkt"])
   df_geo.write.format("json").mode("overwrite").save(geofences_path)
   print(f"Wrote {len(geofences_data)} geofences to {geofences_path}")
   ```
5. Run the notebook cell (Shift + Enter).

After the run completes, the volume contains `gps` (raw pings) and `geofences` (polygons in WKT). In the next step, you ingest the GPS data into a bronze table.
