---
id: "TOOLS/Databricks/MS_Learn/23_Developers/python/05_Additional_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/languages/python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks for Python developers - Additional resources

[← IDEs, developer tools, and SDKs](<04_IDEs_developer_tools_and_SDKs.md>) · [overview ↑](<_index.md>) · section 5/5 of [Azure Databricks for Python developers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about developing notebooks and jobs in Azure Databricks using the Python language. This article provides links to tutorials and key references and tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/languages/python](https://learn.microsoft.com/en-us/azure/databricks/languages/python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- The [Databricks Academy](https://databricks.com/learn/training/home) offers self-paced and instructor-led courses on many topics.
- [Databricks Labs](https://github.com/databrickslabs) provides tools for Python development in Databricks such as the [pytest plugin](https://github.com/databrickslabs/pytester) and the [pylint plugin](https://github.com/databrickslabs/pylint-plugin). Azure Databricks also offers features to help manage [Python unit test files in the workspace](<../../06_Data_guides/python_unit_tests.md>).
- Features that support interoperability between PySpark and pandas include the following:
  - [pandas function APIs](<../../22_Apache_Spark/pandas_function_apis.md>)
  - [pandas user-defined functions](<../pandas/_index.md>)
  - [Convert between PySpark and pandas DataFrames](<../../22_Apache_Spark/pyspark_pandas_conversion.md>)
- Python and SQL database connectivity tools include:
  - The [Databricks SQL Connector for Python](<../python_sql_connector/_index.md>) allows you to use Python code to run SQL commands on Azure Databricks resources.
  - [pyodbc](<../pyodbc/_index.md>) allows you to connect from your local Python code through ODBC to data stored in the Databricks lakehouse.

- FAQs and tips for moving Python workloads to Databricks can be found in the [Databricks Knowledge Base](https://kb.databricks.com/python-azure).
