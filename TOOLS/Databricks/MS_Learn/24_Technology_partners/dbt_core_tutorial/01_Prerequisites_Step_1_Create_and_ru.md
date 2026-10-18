---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/dbt_core_tutorial/01_Prerequisites_Step_1_Create_and_ru"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/dbt-core-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create, run, and test dbt models locally - Prerequisites + Step 1: Create and run models

[← overview](<_index.md>) · [Step 2: Create and run more complex models →](<02_Step_2_Create_and_run_more_complex.md>) · section 1/5 of [Tutorial: Create, run, and test dbt models locally](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to connect your Azure Databricks workspace to dbt Core, an open-source command line tool that enables data teams to transform data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/dbt-core-tutorial](https://learn.microsoft.com/en-us/azure/databricks/integrations/dbt-core-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

To follow this tutorial, you must first connect your Azure Databricks workspace to dbt Core. For more information, see [Connect to dbt Core](<../dbt.md>).

In this step, you use your favorite text editor to create *models*, which are `select` statements that create either a new view (the default) or a new table in a database, based on existing data in that same database. This procedure creates a model based on the sample `diamonds` table from the [Sample datasets](<../../06_Data_guides/databricks_datasets.md>).

Tip

If your workspace is enabled for Unity Catalog with a serverless SQL warehouse, Databricks recommends materializing production models that must stay current as materialized views or streaming tables rather than as tables or views. These materializations refresh incrementally instead of recomputing the full result on every run. See [Step 4: Keep models fresh with materialized views and streaming tables](#materialized-views).

Use the following code to create this table.

```sql
DROP TABLE IF EXISTS diamonds;

CREATE TABLE diamonds USING CSV OPTIONS (path "/databricks-datasets/Rdatasets/data-001/csv/ggplot2/diamonds.csv", header "true")
```

1. In the project's `models` directory, create a file named `diamonds_four_cs.sql` with the following SQL statement. This statement selects only the carat, cut, color, and clarity details for each diamond from the `diamonds` table. The `config` block instructs dbt to create a table in the database based on this statement.

   ```
   {{ config(
     materialized='table',
     file_format='delta'
   ) }}
   ```

   ```sql
   select carat, cut, color, clarity
   from diamonds
   ```

   Tip

   For additional `config` options such as using the Delta file format and the `merge` incremental strategy, see [Databricks configurations](https://docs.getdbt.com/reference/resource-configs/databricks-configs) in the dbt documentation.
2. In the project's `models` directory, create a second file named `diamonds_list_colors.sql` with the following SQL statement. This statement selects unique values from the `colors` column in the `diamonds_four_cs` table, sorting the results in alphabetical order first to last. Because there is no `config` block, this model instructs dbt to create a view in the database based on this statement.

   ```sql
   select distinct color
   from {{ ref('diamonds_four_cs') }}
   sort by color asc
   ```
3. In the project's `models` directory, create a third file named `diamonds_prices.sql` with the following SQL statement. This statement averages diamond prices by color, sorting the results by average price from highest to lowest. This model instructs dbt to create a view in the database based on this statement.

   ```sql
   select color, avg(price) as price
   from diamonds
   group by color
   order by price desc
   ```
4. With the virtual environment activated, run the `dbt run` command with the paths to the three preceding files. In the `default` database (as specified in the `profiles.yml` file), dbt creates one table named `diamonds_four_cs` and two views named `diamonds_list_colors` and `diamonds_prices`. dbt gets these view and table names from their related `.sql` file names.

   ```bash
   dbt run --model models/diamonds_four_cs.sql models/diamonds_list_colors.sql models/diamonds_prices.sql
   ```

   ```console
   ...
   ... | 1 of 3 START table model default.diamonds_four_cs.................... [RUN]
   ... | 1 of 3 OK created table model default.diamonds_four_cs............... [OK ...]
   ... | 2 of 3 START view model default.diamonds_list_colors................. [RUN]
   ... | 2 of 3 OK created view model default.diamonds_list_colors............ [OK ...]
   ... | 3 of 3 START view model default.diamonds_prices...................... [RUN]
   ... | 3 of 3 OK created view model default.diamonds_prices................. [OK ...]
   ... |
   ... | Finished running 1 table model, 2 view models ...

   Completed successfully

   Done. PASS=3 WARN=0 ERROR=0 SKIP=0 TOTAL=3
   ```
5. Run the following SQL code to list information about the new views and to select all rows from the table and views.

   If you are connecting to a cluster, you can run this SQL code from a [notebook](<../../20_Notebooks/notebooks_manage.md#create-a-notebook>) that is connected to the cluster, specifying SQL as the default language for the notebook. If you are connecting to a SQL warehouse, you can run this SQL code from a [query](<../../09_Data_warehousing/write_queries.md#create-a-query>).

   ```sql
   SHOW views IN default;
   ```

   ```console
   +-----------+----------------------+-------------+
   | namespace | viewName             | isTemporary |
   +===========+======================+=============+
   | default   | diamonds_list_colors | false       |
   +-----------+----------------------+-------------+
   | default   | diamonds_prices      | false       |
   +-----------+----------------------+-------------+
   ```

   ```sql
   SELECT * FROM diamonds_four_cs;
   ```

   ```console
   +-------+---------+-------+---------+
   | carat | cut     | color | clarity |
   +=======+=========+=======+=========+
   | 0.23  | Ideal   | E     | SI2     |
   +-------+---------+-------+---------+
   | 0.21  | Premium | E     | SI1     |
   +-------+---------+-------+---------+
   ...
   ```

   ```sql
   SELECT * FROM diamonds_list_colors;
   ```

   ```console
   +-------+
   | color |
   +=======+
   | D     |
   +-------+
   | E     |
   +-------+
   ...
   ```

   ```sql
   SELECT * FROM diamonds_prices;
   ```

   ```console
   +-------+---------+
   | color | price   |
   +=======+=========+
   | J     | 5323.82 |
   +-------+---------+
   | I     | 5091.87 |
   +-------+---------+
   ...
   ```
