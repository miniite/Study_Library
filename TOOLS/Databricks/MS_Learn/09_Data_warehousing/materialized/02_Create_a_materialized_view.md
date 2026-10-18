---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/materialized/02_Create_a_materialized_view"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone materialized views - Create a materialized view

[← What are standalone materialized views?](<01_What_are_standalone_materialized_v.md>) · [Refresh a materialized view →](<03_Refresh_a_materialized_view.md>) · section 2/7 of [Use standalone materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Create, refresh, and query standalone materialized views with `CREATE MATERIALIZED VIEW` to precompute results and speed up analytical queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/materialized); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Standalone materialized view `CREATE` operations use a Databricks SQL warehouse to create and load data in the materialized view. Creating a materialized view is a synchronous operation, which means that the `CREATE MATERIALIZED VIEW` command blocks until the materialized view is created and the initial data load finishes. A serverless pipeline is automatically created for every standalone materialized view. When the materialized view is [refreshed](#mv-refresh), the pipeline processes the refresh.

To create a materialized view, use the `CREATE MATERIALIZED VIEW` statement. To submit a create statement, use the SQL editor in the Azure Databricks UI, the [Databricks SQL CLI](<../../23_Developers/databricks_sql_cli/_index.md>), or the [Databricks SQL API](<../../23_Developers/sql_execution_tutorial/_index.md>).

The user who creates a materialized view is the materialized view owner.

### Ad-hoc materialized view

The following example creates the materialized view `mv1` from the base table `base_table1`:

```sql
-- This query defines the materialized view:
CREATE OR REPLACE MATERIALIZED VIEW mv1
AS SELECT
  date,
  sum(sales) AS sum_of_sales
FROM
  base_table1
GROUP BY
  date;
```

### On-trigger materialized view

The following example creates a materialized view that automatically refreshes whenever the upstream source data changes using `TRIGGER ON UPDATE`. Use this approach for production workloads, especially when upstream dependencies don't run on predictable schedules.

```sql
-- Refresh automatically when the source table is updated.
CREATE OR REPLACE MATERIALIZED VIEW mv_trigger
  TRIGGER ON UPDATE
AS SELECT
  date,
  sum(sales) AS sum_of_sales
FROM
  base_table1
GROUP BY
  date;
```

### Scheduled materialized view

The following example creates a materialized view with a daily CRON refresh schedule at 3:30 AM UTC. Expressions and aggregates in the `SELECT` clause must use aliases. `GROUP BY` column references don't require aliases.

```sql
-- Refresh nightly at 3:30 AM UTC.
-- The cron expression uses six space-separated fields: seconds minutes hours day-of-month month day-of-week
-- Use '?' for either day-of-month or day-of-week to leave it unspecified.
CREATE OR REPLACE MATERIALIZED VIEW daily_revenue_by_region
  SCHEDULE CRON '0 30 3 * * ?' AT TIME ZONE 'UTC'
AS SELECT
  date_trunc('day', order_time) AS sales_date,
  region,
  sum(revenue) AS total_revenue,
  count(*) AS order_count
FROM
  orders
GROUP BY sales_date, region;
```

For more scheduling options, including `SCHEDULE EVERY` syntax and additional CRON examples, see [Schedule refreshes](<../schedule_refreshes/_index.md>).

When you create a materialized view using the `CREATE OR REPLACE MATERIALIZED VIEW` statement, the initial data refresh and population begins immediately. This does not consume SQL warehouse compute. Instead, a serverless pipeline is used for creation and subsequent refreshes. See [How are standalone materialized views refreshed?](#mv-refresh-processing).

Column comments on a base table are automatically propagated to the new materialized view on create only. To add a schedule, table constraints, or other properties, modify the materialized view definition (the SQL query).

The same SQL statement refreshes a materialized view if called a subsequent time, or on a schedule. A refresh done in this way acts as any other refresh. For details, see [Refresh a materialized view](#mv-refresh).

To learn more about configuring a materialized view, see [Configure standalone materialized views](<../materialized_configure.md>). To learn about the complete syntax for creating a materialized view, see [CREATE MATERIALIZED VIEW](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-materialized-view). To learn about loading data in different formats and from different places, see [Load data in pipelines](<../../07_Data_Engineering/load/_index.md>).

### Load data from external systems

Materialized views can be created on external data using Lakehouse Federation for [supported data sources](<../../06_Data_guides/database_federation/_index.md>). For information on loading data from sources not supported by Lakehouse Federation, see [Data format options](<../../06_Data_guides/formats.md>). For general information about loading data, including examples, see [Load data in pipelines](<../../07_Data_Engineering/load/_index.md>).

### Hide sensitive data

You can use materialized views to hide sensitive data from users accessing the table. One way to do this is to create the query so it doesn't include that data in the first place. But you can also mask columns or filter rows based on the permissions of the querying user. For example, you could hide the `tax_id` column for users that are not in the group `HumanResourcesDept`. To do this, use the `ROW FILTER` and `MASK` syntax during the creation of the materialized view. For more information, see [Row filters and column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>).
