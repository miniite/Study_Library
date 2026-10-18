---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_spatial_pipelines/04_Step_3_Ingest_GPS_data_into_a_bron"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build a geospatial pipeline with native spatial types - Step 3: Ingest GPS data into a bronze streaming table

[← Step 2: Create the sample GPS and geofence data](<03_Step_2_Create_the_sample_GPS_and_g.md>) · [Step 4: Add a silver streaming table with geometry points →](<05_Step_4_Add_a_silver_streaming_tabl.md>) · section 4/8 of [Tutorial: Build a geospatial pipeline with native spatial types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Build a geospatial Lakeflow pipeline that ingests GPS data, converts coordinates to native GEOMETRY types, and spatial-joins against warehouse geofences.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Ingest the raw GPS JSON from the volume incrementally using Auto Loader and write into a bronze streaming table.

1. In the asset browser, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add**, then **Transformation**.
2. Set **Name** to `gps_bronze`, choose **SQL** or **Python**, and click **Create**.
3. Replace the file contents with the following (use the tab that matches your language). Replace `<catalog>` and `<schema>` with your default catalog and schema.

   ### SQL

   ```sql
   CREATE OR REFRESH STREAMING TABLE gps_bronze
   COMMENT "Raw GPS pings ingested from volume using Auto Loader";

   CREATE FLOW gps_bronze_ingest_flow AS
   INSERT INTO gps_bronze BY NAME
   SELECT *
   FROM STREAM read_files(
     "/Volumes/<catalog>/<schema>/raw_data/gps",
     format => "json",
     inferColumnTypes => "true"
   )
   ```

   ### Python

   ```python
   from pyspark import pipelines as dp

   path = "/Volumes/<catalog>/<schema>/raw_data/gps"

   dp.create_streaming_table(
     name="gps_bronze",
     comment="Raw GPS pings ingested from volume using Auto Loader",
   )

   @dp.append_flow(target="gps_bronze", name="gps_bronze_ingest_flow")
   def gps_bronze_ingest_flow():
       return (
           spark.readStream.format("cloudFiles")
           .option("cloudFiles.format", "json")
           .option("cloudFiles.inferColumnTypes", "true")
           .load(path)
       )
   ```
4. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) **Run file** or **Run pipeline** to run an update.

When the update completes, the pipeline graph shows the `gps_bronze` table. Next, add a silver table that converts coordinates to a native geometry point.
