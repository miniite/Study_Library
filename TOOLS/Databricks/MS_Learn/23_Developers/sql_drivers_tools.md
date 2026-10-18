---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sql_drivers_tools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-drivers-tools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL connectors, libraries, drivers, APIs, and tools

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-drivers-tools)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use SQL connectors, libraries, drivers, APIs and tools to connect and interact with data in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-drivers-tools](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-drivers-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks has SQL connectors, libraries, drivers, APIs, and tools that allow you to connect to Azure Databricks, interact programmatically, and integrate Databricks SQL functionality into applications written in popular languages such as Python, Go, JavaScript and TypeScript.

For recommendations for when to use connectors or drivers, see [Developer tools use cases](<dev_tools.md>).

## Database connectivity

| Feature | Description |
| --- | --- |
| [Databricks JDBC Driver](<jdbc_oss.md>) | Connect Java applications and tools to Azure Databricks using the native JDBC driver developed by Databricks. |
| [Databricks JDBC Driver (Simba)](<jdbc.md>) | Legacy JDBC driver developed by insightsoftware. Use the Databricks JDBC Driver for new projects. |
| [Databricks ODBC Driver](<odbc.md>) | Connect applications and tools to Azure Databricks using the industry-standard Open Database Connectivity (ODBC) protocol. |

## Python libraries and connectors

| Feature | Description |
| --- | --- |
| [SQL connnector for Python](<python_sql_connector/_index.md>) | Run SQL commands directly from Python code with simple setup and minimal dependencies. |
| [SQLAlchemy](<sqlalchemy.md>) | Connect Python applications to Azure Databricks using object-relational mapping instead of writing raw SQL queries. |
| [pyODBC](<pyodbc/_index.md>) | Connect Python applications to Azure Databricks using the ODBC protocol for standard database connectivity. |

## Other language drivers

| Feature | Description |
| --- | --- |
| [SQL Driver for Go](<go_sql_driver/_index.md>) | Connect Go applications to Azure Databricks using familiar SQL database interfaces. |
| [SQL Driver for Node.js](<nodejs_sql_driver/_index.md>) | Connect JavaScript and TypeScript applications to Azure Databricks for data querying and manipulation. |

## APIs and command line tools

| Feature | Description |
| --- | --- |
| [SQL Statement Execution API](<sql_execution_tutorial/_index.md>) | Run SQL statements and retrieve results using a REST API without installing drivers or managing connections. |
| [SQL CLI](<databricks_sql_cli/_index.md>) | Run SQL commands and scripts from the command line for integration with automation workflows. |

## IDE and database tools

| Feature | Description |
| --- | --- |
| [Driver for SQLTools](<sqltools_driver/_index.md>) | Run SQL queries directly against Azure Databricks from within Visual Studio Code. |
| [DataGrip](<datagrip.md>) | Connect to Azure Databricks using DataGrip's database IDE for SQL development with intelligent code completion, schema navigation, and query analysis. |
| [DBeaver](<dbeaver.md>) | Connect to Azure Databricks using DBeaver's multi-platform database tool for SQL editing, schema management, and data migration. |
| [SQL Workbench/J](https://learn.microsoft.com/en-us/azure/databricks/archive/partners/workbenchj) | Connect to Azure Databricks using SQL Workbench/J, a cross-platform Java-based tool for running SQL scripts and managing database connections. |
