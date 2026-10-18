---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/parameters/05_Caveats_and_known_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use parameters with pipelines - Caveats and known limitations

[← Pipeline parameters in Lakeflow Jobs](<04_Pipeline_parameters_in_Lakeflow_Jo.md>) · [Reference parameters using the configuration field →](<06_Reference_parameters_using_the_con.md>) · section 5/6 of [Use parameters with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Parameterize Lakeflow pipeline code so a single pipeline can run against different catalogs, schemas, or tables without editing the source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters](https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Pipelines run one update at a time**: A pipeline can only run a single update at a time. To prevent jobs from failing when multiple updates would otherwise overlap, Azure Databricks caps concurrency to 1 in two scenarios:

  - A job that contains a pipeline task and is configured with `max_concurrent_runs` more than one.
  - A pipeline task wrapped in a [for-each task](<../for_each.md>), regardless of the iteration count.

  The job UI shows a notification when this cap takes effect. Plan around the cap when designing parameterized pipelines that you intend to run with many parameter combinations.
- **Date filters can trigger full refreshes**: A common parameterization use case is to filter data by date. Take care with predicates: filtering on **both** sides of a date range invalidates incremental processing on materialized views and triggers a full refresh on each update.

  ```sql
  -- Triggers a full refresh on each update
  CREATE OR REFRESH MATERIALIZED VIEW recent_orders AS
  SELECT * FROM orders
  WHERE order_date >= :start_date AND order_date < :end_date;
  ```

  ```sql
  -- Processes incrementally
  CREATE OR REFRESH MATERIALIZED VIEW recent_orders AS
  SELECT * FROM orders
  WHERE order_date >= :start_date;
  ```
- **Named parameters are SQL-only**: Named parameter syntax can only be used in SQL source code. To parameterize Python source code, use the **Configuration** field with `spark.conf.get()`. See [Reference parameters using the configuration field](#configuration-field).
