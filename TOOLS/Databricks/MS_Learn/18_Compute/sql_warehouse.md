---
id: "TOOLS/Databricks/MS_Learn/18_Compute/sql_warehouse"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to a SQL warehouse

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about using SQL warehouses, formerly called SQL endpoints, for data warehousing on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A SQL warehouse is a compute resource that lets you query and explore data on Azure Databricks.

Most users have access to SQL warehouses configured by administrators.

For information on serverless compute plane architecture, see [Serverless compute plane](<../17_Architecture/high_level_architecture.md#serverless>).

Databricks recommends using serverless SQL warehouses when available.

## Use SQL warehouses

The SQL warehouses you have access to appear in the compute drop-down menus of workspace UIs that support SQL warehouse compute, including the query editor, Catalog Explorer, and dashboards.

You can also view, sort, and search available SQL warehouses by clicking ![Endpoints Icon](<../_media/warehouses_icon_fbab64_ac3266.png>) **SQL Warehouses** in the sidebar. By default, warehouses are sorted by state (running warehouses first), then in alphabetical order.

The UI indicates whether or not a warehouse is currently running. Running a query against a stopped warehouse starts it automatically if you have access to the warehouse. See [Start a SQL warehouse](#start).

Note

To help you get started, Azure Databricks creates a small SQL warehouse called **Starter Warehouse** automatically. You can edit or delete this SQL warehouse.

Important

You can also attach a notebook to a pro or serverless SQL warehouse. See [Notebooks and SQL warehouses](<../20_Notebooks/notebook_compute.md#notebook-sql-warehouse>) for more information and limitations.

## What are Serverless SQL warehouses?

Note

Before you can create a serverless SQL warehouse in a [region that supports the feature](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support), there might be required steps. See [Set up serverless SQL warehouses](<../25_Administration/serverless.md>).

Databricks SQL delivers optimal price and performance with serverless SQL warehouses. Key advantages of serverless warehouses over pro and classic models include:

- **Instant and elastic compute**: Eliminates waiting for infrastructure resources and avoids resource over-provisioning during usage spikes. Intelligent workload management dynamically handles scaling. See [SQL warehouse types](<warehouse_types.md>) for more information on intelligent workload management and other serverless features.
- **Minimal management overhead**: Capacity management, patching, upgrades, and performance optimization are all handled by Azure Databricks, simplifying operations and leading to predictable pricing.
- **Lower total cost of ownership (TCO)**: Automatic provisioning and scaling of resources as needed helps avoid over-provisioning and reduces idle times, thus lowering TCO.

## Start a SQL warehouse

To manually start a stopped SQL warehouse, click ![Endpoints Icon](<../_media/warehouses_icon_fbab64_ac3266.png>) **SQL Warehouses** in the sidebar then click the start icon next to the warehouse.

Note

You must have at least CAN MONITOR permissions on the SQL warehouse to manually restart it. See [SQL warehouse ACLs](<../26_Security_compliance/access_control/_index.md>).

A SQL warehouse auto-restarts in the following conditions:

- A warehouse is stopped and you attempt to run a query.
- A job assigned to a stopped warehouse is scheduled to run.
- A connection is established to a stopped warehouse from a JDBC/ODBC interface.
- A dashboard associated with a dashboard-level warehouse is opened.

## Create a SQL warehouse

Configuring and launching SQL warehouses requires elevated permissions generally restricted to an administrator. See [SQL warehouse admin settings](<../25_Administration/sql.md>) and [Create a SQL warehouse](<create/_index.md>).

Unity Catalog governs data access permissions on SQL warehouses for most assets. Administrators configure most data access permissions. SQL warehouses can have custom data access configured instead of or in addition to Unity Catalog. See [Data access configurations](<../25_Administration/data_access_configuration.md>).

You should contact an administrator in the following situations:

- You cannot connect to any SQL warehouses.
- You cannot run queries because a SQL warehouse is stopped.
- You cannot access tables or data from your SQL warehouse.

Note

Some organizations might allow users to modify privileges on either database objects or SQL warehouses. Check with your teammates and admins to understand how your organization manages data access.

## Warehouse sizing and autoscaling behavior

For information on how classic and pro SQL warehouses are sized and how autoscaling works, see [SQL warehouse sizing, scaling, and queuing behavior](<warehouse_behavior.md>).

## SQL warehouses and third party BI tools

Databricks SQL supports many third party [BI and visualization tools](<../24_Technology_partners/integrations.md>) that can connect to SQL warehouses, including the following:

- [Power BI with Azure Databricks](<../24_Technology_partners/power_bi.md>)
- [Connect Tableau and Azure Databricks](<../24_Technology_partners/tableau/_index.md>)

## Developer tools for SQL warehouses

You can use the REST API, CLI, and other drivers and integrations to configure and run commands on SQL warehouses. See the following:

- [Databricks SQL REST API](https://docs.databricks.com/api/workspace/warehouses)
- [Databricks SQL Connector for Python](<../23_Developers/python_sql_connector/_index.md>)
- [Databricks SQL CLI](<../23_Developers/databricks_sql_cli/_index.md>)
- [Databricks Driver for SQLTools for Visual Studio Code](<../23_Developers/sqltools_driver/_index.md>)
- [DataGrip integration with Azure Databricks](<../23_Developers/datagrip.md>)
- [DBeaver integration with Azure Databricks](<../23_Developers/dbeaver.md>)
- [Connect to SQL Workbench/J](https://learn.microsoft.com/en-us/azure/databricks/archive/partners/workbenchj)

## SQL warehouses vs SQL endpoints

SQL warehouses and SQL endpoints both refer to a type of SQL-optimized compute resource that powers Databricks SQL. In 2023, SQL endpoints were renamed as SQL warehouses.
