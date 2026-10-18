---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_sql_connector"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Connector for Python

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector)

<!-- explainer:start -->
> **From Microsoft Learn** - Demonstrates how to use the Databricks SQL Connector for Python, a Python library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [Databricks SQL Connector for Python](https://github.com/databricks/databricks-sql-python) is a Python library that allows you to use Python code to run SQL commands on Azure Databricks all-purpose compute and Databricks SQL warehouses. The Databricks SQL Connector for Python is easier to set up and use than similar Python libraries such as [pyodbc](<../pyodbc/_index.md>). This library follows [PEP 249 – Python Database API Specification v2.0](https://www.python.org/dev/peps/pep-0249/).

Important

Databricks SQL Connector for Python version 3.0.0 and above supports native parameterized query execution, which prevents SQL injection and can improve query performance. Previous versions used inline parameterized execution, which is not safe from SQL injection and has other drawbacks. For more information, see [Using Native Parameters](https://github.com/databricks/databricks-sql-python/blob/main/docs/parameters.md).

The Databricks SQL Connector for Python also supports the [SQLAlchemy](https://www.sqlalchemy.org/) dialect for Azure Databricks, but it must be installed to use these features. See [Use SQLAlchemy with Azure Databricks](<../sqlalchemy.md>).

## Sections (read in order)

1. [Requirements + Get started](<01_Requirements_Get_started.md>)
2. [Authentication](<02_Authentication.md>)
3. [Examples](<03_Examples.md>)
4. [Use the Statement Execution API](<04_Use_the_Statement_Execution_API.md>)
5. [Testing](<05_Testing.md>)
6. [API reference](<06_API_reference.md>)
7. [Telemetry collection](<07_Telemetry_collection.md>)
8. [Troubleshooting](<08_Troubleshooting.md>)
