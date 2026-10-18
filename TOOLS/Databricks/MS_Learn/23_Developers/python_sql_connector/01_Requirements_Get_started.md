---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python_sql_connector/01_Requirements_Get_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Connector for Python - Requirements + Get started

[← overview](<_index.md>) · [Authentication →](<02_Authentication.md>) · section 1/8 of [Databricks SQL Connector for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Demonstrates how to use the Databricks SQL Connector for Python, a Python library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/python-sql-connector); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- A development machine running Python 3.8 and above.
- Databricks recommends that you use Python virtual environments, such as those provided by [venv](https://docs.python.org/3/library/venv.html) that are included with Python. Virtual environments help to ensure that you are using the correct versions of Python and the Databricks SQL Connector for Python together. Setting up and using virtual environments is outside of the scope of this article. For more information, see [Creating virtual environments](https://packaging.python.org/en/latest/tutorials/installing-packages/#creating-and-using-virtual-environments).
- An existing [all-purpose compute](<../../18_Compute/compute.md>) or [SQL warehouse](<../../18_Compute/sql_warehouse.md>).

1. Install the Databricks SQL Connector for Python. [PyArrow](https://arrow.apache.org/docs/python/index.html) is an optional dependency of the Databricks SQL Connector for Python and is not installed by default in version 4.0.0 and above of the connector. If PyArrow is not installed, features such as CloudFetch and other Apache Arrow functionality is not available, which may impact the performance for large volumes of data.

   - To install the lean connector, use:

     ```
     pip install databricks-sql-connector
     ```
   - To install the complete connector, including [PyArrow](https://arrow.apache.org/docs/python/index.html), use:

     ```
     pip install databricks-sql-connector[pyarrow]
     ```
2. Gather the following information for the all-purpose compute or SQL warehouse that you want to use:

   ### All-purpose compute

   - The server hostname of the all-purpose compute. You can get this from the **Server Hostname** value in the **[Advanced Options > JDBC/ODBC](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details)** tab for your all-purpose compute.
   - The HTTP path of the all-purpose compute. You can get this from the **HTTP Path** value in the **[Advanced Options > JDBC/ODBC](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details)** tab for your all-purpose compute.

   Note

   The SQL connector does not support connecting to jobs compute.

   ### SQL warehouse

   - The server hostname of the SQL warehouse. You can get this from the **Server Hostname** value in the [Connection Details](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) tab for your SQL warehouse.
   - The HTTP path of the SQL warehouse. You can get this from the **HTTP Path** value in the [Connection Details](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) tab for your SQL warehouse.
