---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_spatial_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build a geospatial pipeline with native spatial types

**Learn page, split into 8 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines)

<!-- explainer:start -->
> **From Microsoft Learn** - Build a geospatial Lakeflow pipeline that ingests GPS data, converts coordinates to native GEOMETRY types, and spatial-joins against warehouse geofences.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You create and deploy a pipeline that ingests GPS data, converts coordinates to native spatial types, and joins against warehouse geofences to track arrivals using Lakeflow pipelines for data orchestration and Auto Loader. This tutorial uses Databricks native spatial types (`GEOMETRY`, `GEOGRAPHY`) and built-in spatial functions such as `ST_Point`, `ST_GeomFromWKT`, and `ST_Contains`, so you can run geospatial workflows at scale without external libraries.

In this tutorial, you will:

- Create a pipeline and generate sample GPS and geofence data in a Unity Catalog volume.
- Ingest raw GPS pings incrementally with Auto Loader into a bronze streaming table.
- Build a silver streaming table that converts latitude and longitude to a native `GEOMETRY` point.
- Create a materialized view of warehouse geofences from WKT polygons.
- Run a spatial join to produce a table of warehouse arrivals (which device entered which geofence).

The result is a medallion-style pipeline: bronze (raw GPS), silver (points as geometry), and gold (geofences and arrival events). See [What is the medallion lakehouse architecture?](<../../17_Architecture/medallion/_index.md>) for more information.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1: Create a pipeline](<02_Step_1_Create_a_pipeline.md>)
3. [Step 2: Create the sample GPS and geofence data](<03_Step_2_Create_the_sample_GPS_and_g.md>)
4. [Step 3: Ingest GPS data into a bronze streaming table](<04_Step_3_Ingest_GPS_data_into_a_bron.md>)
5. [Step 4: Add a silver streaming table with geometry points](<05_Step_4_Add_a_silver_streaming_tabl.md>)
6. [Step 5: Create the warehouse geofences gold table](<06_Step_5_Create_the_warehouse_geofen.md>)
7. [Step 6: Create the warehouse arrivals table with a spatial join](<07_Step_6_Create_the_warehouse_arriva.md>)
8. [Verify the spatial join](<08_Verify_the_spatial_join.md>)
