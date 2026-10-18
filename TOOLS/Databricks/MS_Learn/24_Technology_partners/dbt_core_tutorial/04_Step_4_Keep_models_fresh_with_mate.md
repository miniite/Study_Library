---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/dbt_core_tutorial/04_Step_4_Keep_models_fresh_with_mate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/dbt-core-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create, run, and test dbt models locally - Step 4: Keep models fresh with materialized views and streaming tables

[← Step 3: Create and run tests](<03_Step_3_Create_and_run_tests.md>) · [Step 5: Clean up →](<05_Step_5_Clean_up.md>) · section 4/5 of [Tutorial: Create, run, and test dbt models locally](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to connect your Azure Databricks workspace to dbt Core, an open-source command line tool that enables data teams to transform data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/dbt-core-tutorial](https://learn.microsoft.com/en-us/azure/databricks/integrations/dbt-core-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a model must stay current as new data arrives, materialize it as a materialized view or a streaming table instead of a table or view. A materialized view incrementally refreshes the results of its query, so Azure Databricks updates only what changed instead of recomputing the entire result on each run, which makes materialized views a good fit for aggregations and data served to dashboards. A streaming table incrementally ingests append-only or streaming source data, such as files that arrive in cloud storage, without reprocessing rows it has already read. Both are backed by Lakeflow pipelines and are the recommended materializations for production transformations that must stay up to date.

Note

This step requires a workspace that is enabled for Unity Catalog with a serverless SQL warehouse. The `materialized_view` materialization is built into dbt, while `streaming_table` is provided by the `dbt-databricks` adapter.

1. In the project's `models` directory, create a file named `diamonds_prices_mv.sql` with the following SQL statement. This is the same aggregation as the `diamonds_prices` view, but the `config` block instructs dbt to create a materialized view. Unlike the view, which recomputes on every query, the materialized view precomputes the result and refreshes it incrementally.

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
2. In the project's `models` directory, create a file named `diamonds_raw_stream.sql` with the following SQL statement. The `config` block instructs dbt to create a streaming table that incrementally ingests the source `diamonds` CSV file. The `read_files` table-valued function reads the file, and the `STREAM` keyword processes only newly arrived data on each refresh.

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
3. With the virtual environment activated, run the `dbt run` command with the paths to the two preceding files.

   ```bash
   dbt run --model models/diamonds_prices_mv.sql models/diamonds_raw_stream.sql
   ```

Keep the following behaviors in mind when you update these models:

- Changing the query of a streaming table doesn't reprocess data that was already ingested. dbt uses `CREATE OR REFRESH`, which applies the updated query to future rows only. To reprocess the available source data, run with `--full-refresh`.
- Changing the configuration of a materialized view requires dbt to drop and recreate it, except for schedule changes.
- Tags that you set with `databricks_tags` can't be removed through dbt after they're applied. To remove a tag, use Azure Databricks directly or a post-hook.

For the full list of supported configurations, such as scheduled refreshes, partitioning, and row filters, see [Materialized views and streaming tables](https://docs.getdbt.com/reference/resource-configs/databricks-configs#materialized-views-and-streaming-tables) in the dbt documentation.
