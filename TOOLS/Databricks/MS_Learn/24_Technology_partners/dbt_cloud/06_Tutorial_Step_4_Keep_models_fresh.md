---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/dbt_cloud/06_Tutorial_Step_4_Keep_models_fresh"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to dbt Cloud - Tutorial - Step 4: Keep models fresh with materialized views and streaming tables

[← Tutorial - Step 3: Create and run tests](<05_Tutorial_Step_3_Create_and_run_tes.md>) · [Tutorial - Step 5: Clean up →](<07_Tutorial_Step_5_Clean_up.md>) · section 6/9 of [Connect to dbt Cloud](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Learn how to connect your Azure Databricks workspace to dbt Cloud, a hosted service that helps data analysts and engineers productionize dbt deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud](https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt-cloud); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a model must stay current as new data arrives, materialize it as a materialized view or a streaming table instead of a table or view. A materialized view incrementally refreshes the results of its query, so Azure Databricks updates only what changed instead of recomputing the entire result on each run, which makes materialized views a good fit for aggregations and data served to dashboards. A streaming table incrementally ingests append-only or streaming source data, such as files that arrive in cloud storage, without reprocessing rows it has already read. Both are backed by Lakeflow pipelines and are the recommended materializations for production transformations that must stay up to date.

Note

This step requires a workspace that is enabled for Unity Catalog with a serverless SQL warehouse. The `materialized_view` materialization is built into dbt, while `streaming_table` is provided by the `dbt-databricks` adapter.

1. Create the materialized view model: Click ![Create New File icon](<../../_media/dbt_cloud_create_new_file_46c4d3_26bf08.png>) (**Create New File**) in the upper-right corner.
2. In the text editor, enter the following SQL statement. This is the same aggregation as the `diamonds_prices` view, but the `config` block instructs dbt to create a materialized view. Unlike the view, which recomputes on every query, the materialized view precomputes the result and refreshes it incrementally.

   ```
   {{ config(
     materialized='materialized_view'
   ) }}
   ```

   ```sql
   select color, avg(price) as price
   from diamonds
   group by color
   order by price desc
   ```
3. Click **Save As**.
4. For the filename, enter `models/diamonds_prices_mv.sql` and then click **Create**.
5. Create the streaming table model: Click ![Create New File icon](<../../_media/dbt_cloud_create_new_file_46c4d3_26bf08.png>) (**Create New File**) in the upper-right corner.
6. In the text editor, enter the following SQL statement. The `config` block instructs dbt to create a streaming table that incrementally ingests the source `diamonds` CSV file. The `read_files` table-valued function reads the file, and the `STREAM` keyword processes only newly arrived data on each refresh.

   ```
   {{ config(
     materialized='streaming_table'
   ) }}
   ```

   ```sql
   select * from stream read_files(
     '/databricks-datasets/Rdatasets/data-001/csv/ggplot2/diamonds.csv',
     format => 'csv',
     header => true
   )
   ```
7. Click **Save As**.
8. For the filename, enter `models/diamonds_raw_stream.sql` and then click **Create**.
9. Run the models: In the command line, run the `dbt run` command with the paths to the two preceding files.

   ```bash
   dbt run --model models/diamonds_prices_mv.sql models/diamonds_raw_stream.sql
   ```

Keep the following behaviors in mind when you update these models:

- Changing the query of a streaming table doesn't reprocess data that was already ingested. dbt uses `CREATE OR REFRESH`, which applies the updated query to future rows only. To reprocess the available source data, run with `--full-refresh`.
- Changing the configuration of a materialized view requires dbt to drop and recreate it, except for schedule changes.
- Tags that you set with `databricks_tags` can't be removed through dbt after they're applied. To remove a tag, use Azure Databricks directly or a post-hook.

For the full list of supported configurations, such as scheduled refreshes, partitioning, and row filters, see [Materialized views and streaming tables](https://docs.getdbt.com/reference/resource-configs/databricks-configs#materialized-views-and-streaming-tables) in the dbt documentation.
