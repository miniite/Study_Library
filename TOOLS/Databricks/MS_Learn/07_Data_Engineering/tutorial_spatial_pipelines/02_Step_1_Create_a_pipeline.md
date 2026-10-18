---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_spatial_pipelines/02_Step_1_Create_a_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build a geospatial pipeline with native spatial types - Step 1: Create a pipeline

[← Requirements](<01_Requirements.md>) · [Step 2: Create the sample GPS and geofence data →](<03_Step_2_Create_the_sample_GPS_and_g.md>) · section 2/8 of [Tutorial: Build a geospatial pipeline with native spatial types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Build a geospatial Lakeflow pipeline that ingests GPS data, converts coordinates to native GEOMETRY types, and spatial-joins against warehouse geofences.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-spatial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a new ETL pipeline and set the default catalog and schema for your tables.

1. In your workspace, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **New** in the sidebar, then select **ETL Pipeline**. This opens the pipeline editor with a default pipeline name like `New Pipeline <date> <time>`.
2. Select the name and enter a descriptive name, such as `Spatial pipeline tutorial`.
3. To the right of the name, click the catalog and schema to choose defaults for which you have write permissions.

   This catalog and schema are used by default when you do not specify a catalog or schema in your code. Replace `<catalog>` and `<schema>` in the following steps with the values you choose here.
4. (Optional) In the `my_transformation` source file created for you, select **Python** or **SQL** from the language drop-down list to set the language for the file.
5. Click ![Code icon.](<../../_media/codeicon_10f426_d14f24.svg>) **Use sample code**.

The Lakeflow Pipelines Editor opens with sample files in your pipeline. Next, create the sample GPS and geofence data.
