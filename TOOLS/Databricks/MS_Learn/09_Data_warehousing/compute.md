---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Requirements for standalone pipelines

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/compute)

<!-- explainer:start -->
> **From Microsoft Learn** - Requirements for standalone materialized views and streaming tables: SQL warehouse or serverless general compute, permissions, and regional availability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/compute](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Creating and refreshing standalone materialized views and streaming tables requires a serverless-enabled, Unity Catalog-enabled workspace, and either a SQL warehouse or a notebook on serverless general compute.

You can create and refresh standalone materialized views and streaming tables using a SQL warehouse. To submit `CREATE` and `REFRESH` statements, use the SQL editor in the Azure Databricks UI, the [Databricks SQL CLI](<../23_Developers/databricks_sql_cli/_index.md>), or the [Databricks SQL API](<../23_Developers/sql_execution_tutorial/_index.md>).

You can also create and refresh standalone materialized views and streaming tables from a notebook running on serverless general compute (Beta). See [Notebooks](#notebooks).

## Requirements

The following requirements apply to all standalone pipelines.

You must have:

- An Azure Databricks account with serverless enabled. See [Set up serverless SQL warehouses](<../25_Administration/serverless.md>).
- A workspace with Unity Catalog enabled. See [Get started with Unity Catalog](<../27_Unity_Catalog/get_started.md>).

### Permissions to create or refresh

The owner (the user who creates the table) must have the following permissions:

- `SELECT` privilege on the base tables.
- `USE CATALOG` and `USE SCHEMA` privileges on the catalog and schema containing the source tables.
- `USE CATALOG` and `USE SCHEMA` privileges on the target catalog and schema.
- `CREATE MATERIALIZED VIEW` privilege on the schema containing the materialized view.
- `CREATE TABLE` privilege on the schema containing the streaming table. Pipelines using [legacy publishing mode](<../07_Data_Engineering/live_schema.md>) also require the `CREATE TABLE` privilege for materialized views.

To refresh a standalone materialized view or streaming table:

- You must be in the workspace that created it.
- You must have the `REFRESH` privilege on the table. Owners have this privilege implicitly.

## Source table requirements

For incremental refresh of materialized views from Delta tables, the source tables must have [row tracking enabled](<materialized/_index.md>).

## SQL warehouses

To create or refresh standalone materialized views and streaming tables using a SQL warehouse, you must have a Unity Catalog-enabled pro or serverless SQL warehouse.

- Your workspace must be in a region that supports [serverless SQL warehouses](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure).

## Notebooks

You can create and refresh standalone materialized views and streaming tables from a notebook with serverless general compute.

### Serverless general compute

Important

Creating and refreshing standalone materialized views and streaming tables from a notebook on serverless general compute is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). This feature is available in all regions that support serverless compute. See [Regional availability](#regional-availability).

You can create and refresh standalone materialized views and streaming tables from a notebook attached to serverless general compute. This option is useful when you want to define and run materialized views or streaming tables alongside other notebook-based workflows without provisioning a SQL warehouse.

To create and refresh standalone materialized views and streaming tables with Python in a notebook, see [Use Python with standalone pipelines](<using_python/_index.md>).

### Serverless general compute requirements

- A notebook attached to serverless general compute.
- Databricks Runtime 18.1 or above. Interactive notebooks meet this requirement automatically; jobs pinned to an older version do not.
- Your workspace must be in a region that supports [serverless compute](#regional-availability).

### Limitations

- Only the table owner can refresh the table. To allow another user to refresh, change the owner. See [Change the owner of a streaming table](<streaming/_index.md>) and [Change the owner of a materialized view](<materialized_configure.md#change-owner>).
- Asynchronous refreshes are not supported. Use a synchronous refresh instead.
- The preview channel is not supported. Tables created on serverless general compute use the `current` channel.
- A table can only be refreshed using the compute type it was created with. A table created on a SQL warehouse must be refreshed on a SQL warehouse, and a table created on serverless general compute must be refreshed on serverless general compute. To check the compute type, view the table in [Catalog Explorer](<../06_Data_guides/catalog_explorer.md>).
- Cost attribution and control are not available. Use a SQL warehouse if you need per-table cost attribution.
- Vertical autoscaling on out-of-memory errors is not available.
- Retries for schema upgrades are not available.
- Performance mode selection on refresh is not available. See [Select a performance mode for scheduled refreshes](<schedule_refreshes/_index.md>).

Note

In a notebook on serverless general compute, you can submit `CREATE` and `REFRESH` statements with `spark.sql`, or define the table in Python with the pipelines decorators. See [Use Python with standalone pipelines](<using_python/_index.md>).

## Query requirements

To query a standalone materialized view or streaming table, you must be the owner, or you must have `SELECT` on the table along with `USE CATALOG` and `USE SCHEMA` on its parents.

You must use one of the following compute resources:

- SQL warehouse
- Lakeflow pipelines interfaces
- Standard access mode compute (formerly shared access mode)
- Dedicated access mode compute (formerly single user access mode) on Databricks Runtime 15.4 or above, if the workspace is enabled for serverless compute. See [Fine-grained access control on dedicated compute](<../18_Compute/single_user_fgac/_index.md>). If you are the owner, you can use dedicated access mode compute running Databricks Runtime 14.3 or above.

For streaming tables on Databricks Runtime 15.3 and below, you can use dedicated compute to query an streaming table only if you own it. Databricks Runtime 15.4 LTS and above support querying pipeline-generated tables on dedicated compute even if you aren't the owner. You might be charged for serverless compute resources when you use dedicated compute to run data filtering operations. See [Fine-grained access control on dedicated compute](<../18_Compute/single_user_fgac/_index.md>).

## Regional availability

Tables created and refreshed using a Databricks SQL warehouse are available in all regions that support serverless Databricks SQL warehouses.

Creating and refreshing standalone materialized views and streaming tables on serverless general compute is available in all regions that support serverless compute.

For the list of supported regions for both compute options, see [Serverless availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure).
