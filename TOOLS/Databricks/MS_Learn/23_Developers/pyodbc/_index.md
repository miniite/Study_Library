---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pyodbc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Python and pyodbc to Azure Databricks

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect to data in Azure Databricks from your local Python code by using the pyodbc open source module.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/pyodbc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can connect from your local Python code through ODBC to data in a Azure Databricks cluster or SQL warehouse. To do this, you can use the open source Python code module `pyodbc`.

Follow these instructions to install, configure, and use `pyodbc`.

For more information about `pyodbc`, see the [pyodbc Wiki](https://github.com/mkleehammer/pyodbc/wiki).

Note

Databricks offers the [Databricks SQL Connector for Python](<../python_sql_connector/_index.md>) as an alternative to `pyodbc`. The Databricks SQL Connector for Python is easier to set up and use, and has a more robust set of coding constructs, than `pyodbc`. However `pyodbc` may have better performance when fetching queries results above 10 MB.

These instructions were tested with [Databricks ODBC driver](https://databricks.com/spark/odbc-drivers-download) 2.7.5, [pyodbc](https://pypi.org/project/pyodbc/) 5.0.1, and [unixODBC](https://www.unixodbc.org/) 2.3.12.

## Sections (read in order)

1. [Requirements + Step 1: Download, install, and configure software](<01_Requirements_Step_1_Download_insta.md>)
2. [Step 2: Test your configuration](<02_Step_2_Test_your_configuration.md>)
3. [Using a DSN-less connection](<03_Using_a_DSN_less_connection.md>)
4. [Troubleshooting](<04_Troubleshooting.md>)
