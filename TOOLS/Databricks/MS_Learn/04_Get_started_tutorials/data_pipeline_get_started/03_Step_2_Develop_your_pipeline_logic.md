---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/data_pipeline_get_started/03_Step_2_Develop_your_pipeline_logic"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline with Lakeflow pipelines - Step 2: Develop your pipeline logic

[← Step 1: Create a pipeline](<02_Step_1_Create_a_pipeline.md>) · [Step 3: Explore the datasets created by your pipeline →](<04_Step_3_Explore_the_datasets_create.md>) · section 3/5 of [Tutorial: Build an ETL pipeline with Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to create and deploy an ETL (extract, transform, and load) pipeline with Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started](https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you will use the [Lakeflow Pipelines Editor](<../../07_Data_Engineering/multi_file_editor/_index.md>) to develop and validate source code for the pipeline interactively.

The code uses Auto Loader for incremental data ingestion. Auto Loader automatically detects and processes new files as they arrive in cloud object storage. To learn more, see [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/)

A sample source code file has been created in the transformations folder of your pipeline. By default, all \*.py and \*.sql files in the transformations folder are part of the source for your pipeline.

1. In the transformations folder, open the sample transformation file and replace the sample code with the following. Be sure to use the language that you selected in Step 1.

   ### Python

   ```python
   # Import modules
   from pyspark import pipelines as dp
   from pyspark.sql.functions import *
   from pyspark.sql.types import DoubleType, IntegerType, StringType, StructType, StructField

   # Define the path to the source data
   file_path = f"/databricks-datasets/songs/data-001/"

   # Define a streaming table to ingest data from a volume
   schema = StructType(
     [
       StructField("artist_id", StringType(), True),
       StructField("artist_lat", DoubleType(), True),
       StructField("artist_long", DoubleType(), True),
       StructField("artist_location", StringType(), True),
       StructField("artist_name", StringType(), True),
       StructField("duration", DoubleType(), True),
       StructField("end_of_fade_in", DoubleType(), True),
       StructField("key", IntegerType(), True),
       StructField("key_confidence", DoubleType(), True),
       StructField("loudness", DoubleType(), True),
       StructField("release", StringType(), True),
       StructField("song_hotnes", DoubleType(), True),
       StructField("song_id", StringType(), True),
       StructField("start_of_fade_out", DoubleType(), True),
       StructField("tempo", DoubleType(), True),
       StructField("time_signature", DoubleType(), True),
       StructField("time_signature_confidence", DoubleType(), True),
       StructField("title", StringType(), True),
       StructField("year", IntegerType(), True),
       StructField("partial_sequence", IntegerType(), True)
     ]
   )

   @dp.table(
     comment="Raw data from a subset of the Million Song Dataset; a collection of features and metadata for contemporary music tracks."
   )
   def songs_raw():
     return (spark.readStream
       .format("cloudFiles")
       .schema(schema)
       .option("cloudFiles.format", "csv")
       .option("sep","\t")
       .load(file_path))

   # Define a materialized view that validates data and renames a column
   @dp.materialized_view(
     comment="Million Song Dataset with data cleaned and prepared for analysis."
   )
   @dp.expect("valid_artist_name", "artist_name IS NOT NULL")
   @dp.expect("valid_title", "song_title IS NOT NULL")
   @dp.expect("valid_duration", "duration > 0")
   def songs_prepared():
     return (
       spark.read.table("songs_raw")
         .withColumnRenamed("title", "song_title")
         .select("artist_id", "artist_name", "duration", "release", "tempo", "time_signature", "song_title", "year")
     )

   # Define a materialized view that has a filtered, aggregated, and sorted view of the data
   @dp.materialized_view(
     comment="A table summarizing counts of songs released by the artists who released the most songs each year."
   )
   def top_artists_by_year():
     return (
       spark.read.table("songs_prepared")
         .filter(expr("year > 0"))
         .groupBy("artist_name", "year")
         .count().withColumnRenamed("count", "total_number_of_songs")
         .sort(desc("total_number_of_songs"), desc("year"))
     )
   ```

   ### SQL

   ```sql
   -- Define a streaming table to ingest data from a volume
   CREATE OR REFRESH STREAMING TABLE songs_raw
   COMMENT "Raw data from a subset of the Million Song Dataset; a collection of features and metadata for contemporary music tracks."
   AS SELECT *
   FROM STREAM read_files(
     '/databricks-datasets/songs/data-001/part*',
     format => "csv",
     header => "false",
     delimiter => "\t",
     schema => """
       artist_id STRING,
       artist_lat DOUBLE,
       artist_long DOUBLE,
       artist_location STRING,
       artist_name STRING,
       duration DOUBLE,
       end_of_fade_in DOUBLE,
       key INT,
       key_confidence DOUBLE,
       loudness DOUBLE,
       release STRING,
       song_hotnes DOUBLE,
       song_id STRING,
       start_of_fade_out DOUBLE,
       tempo DOUBLE,
       time_signature INT,
       time_signature_confidence DOUBLE,
       title STRING,
       year INT,
       partial_sequence STRING
     """,
     schemaEvolutionMode => "none");

   -- Define a materialized view that validates data and renames a column
   CREATE OR REFRESH MATERIALIZED VIEW songs_prepared(
   CONSTRAINT valid_artist_name EXPECT (artist_name IS NOT NULL),
   CONSTRAINT valid_title EXPECT (song_title IS NOT NULL),
   CONSTRAINT valid_duration EXPECT (duration > 0)
   )
   COMMENT "Million Song Dataset with data cleaned and prepared for analysis."
   AS SELECT artist_id, artist_name, duration, release, tempo, time_signature, title AS song_title, year
   FROM songs_raw;

   -- Define a materialized view that has a filtered, aggregated, and sorted view of the data
   CREATE OR REFRESH MATERIALIZED VIEW top_artists_by_year
   COMMENT "A table summarizing counts of songs released by the artists each year, who released the most songs."
   AS SELECT
     artist_name,
     year,
     COUNT(*) AS total_number_of_songs
   FROM songs_prepared
   WHERE year > 0
   GROUP BY artist_name, year
   ORDER BY total_number_of_songs DESC, year DESC;
   ```

   This source includes code for three queries. You could also put those queries in separate files, to organize the files and code the way that you prefer.
2. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) **Run file** or **Run pipeline** to start an update for the connected pipeline. With only one source file in your pipeline, these are functionally equivalent.

When the update completes, the editor is updated with information about your pipeline.

- The pipeline graph, also called the directed acyclic graph (DAG), in the sidebar to the right of your code, shows three tables, `songs_raw`, `songs_prepared`, and `top_artists_by_year`.
- A summary of the update is shown at the top of the pipeline asset browser.
- Details of the tables that were generated are shown in the bottom pane, and you can browse data from the tables by selecting one.

This includes the raw and cleaned up data, as well as some simple analysis to find the top artists by year. In the next step, you create ad-hoc queries for further analysis in a separate file in your pipeline.
