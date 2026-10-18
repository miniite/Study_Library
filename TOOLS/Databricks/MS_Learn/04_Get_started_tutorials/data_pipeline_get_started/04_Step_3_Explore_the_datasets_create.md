---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/data_pipeline_get_started/04_Step_3_Explore_the_datasets_create"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline with Lakeflow pipelines - Step 3: Explore the datasets created by your pipeline

[← Step 2: Develop your pipeline logic](<03_Step_2_Develop_your_pipeline_logic.md>) · [Step 4: Create a job to run the pipeline →](<05_Step_4_Create_a_job_to_run_the_pip.md>) · section 4/5 of [Tutorial: Build an ETL pipeline with Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to create and deploy an ETL (extract, transform, and load) pipeline with Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started](https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you perform ad-hoc queries on the data processed in the ETL pipeline to analyze the song data in the Databricks SQL Editor. These queries use the prepared records created in the previous step.

First, run a query that finds the artists who have released the most songs each year since 1990.

1. From the pipeline asset browser sidebar, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add** then **Exploration**.
2. Enter a **Name** and select **SQL** for the exploration file. A SQL notebook is created in a new `explorations` folder. Files in the `explorations` folder are not run as part of a pipeline update by default. The SQL notebook has cells that you can run together or separately.
3. To create a table of artists that release the most songs in each year after 1990, enter the following code in the new SQL file (if there is sample code in the file, replace it). Because this notebook is not part of the pipeline, it does not use the default catalog and schema. Replace the `<catalog>.<schema>` with the catalog and schema that you used as defaults for the pipeline:

   ```sql
   -- Which artists released the most songs each year in 1990 or later?
   SELECT artist_name, total_number_of_songs, year
     -- replace with the catalog/schema you are using:
     FROM <catalog>.<schema>.top_artists_by_year
     WHERE year >= 1990
     ORDER BY total_number_of_songs DESC, year DESC;
   ```
4. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) or press `Shift + Enter` to run this query.

Now, run another query that finds songs with a 4/4 beat and danceable tempo.

1. Add the following code to the next cell in the same file. Again, replace the `<catalog>.<schema>` with the catalog and schema that you used as defaults for the pipeline:

   ```sql
   -- Find songs with a 4/4 beat and danceable tempo
   SELECT artist_name, song_title, tempo
     -- replace with the catalog/schema you are using:
     FROM <catalog>.<schema>.songs_prepared
     WHERE time_signature = 4 AND tempo between 100 and 140;
   ```
2. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) or press `Shift + Enter` to run this query.
