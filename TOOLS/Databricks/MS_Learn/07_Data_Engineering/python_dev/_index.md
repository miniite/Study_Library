---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/python_dev"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop pipeline code with Python

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev)

<!-- explainer:start -->
> **From Microsoft Learn** - Write Lakeflow pipelines code in Python with `pyspark.pipelines`: define materialized views and streaming tables as decorated functions that return DataFrames.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow pipelines introduce several new Python code constructs for defining materialized views and streaming tables in pipelines. Python support for developing pipelines builds upon the basics of PySpark DataFrame and Structured Streaming APIs.

For users unfamiliar with Python and DataFrames, Databricks recommends using the SQL interface. See [Develop Lakeflow pipelines code with SQL](<../sql_dev/_index.md>). For help deciding between the two interfaces, see [Choose between SQL and Python](<../sql_vs_python.md>).

For a full reference of Lakeflow pipelines Python syntax, see [Lakeflow pipelines Python language reference](<../python_ref.md>).

## Sections (read in order)

1. [Basics of Python for pipeline development](<01_Basics_of_Python_for_pipeline_deve.md>)
2. [Create a materialized view or streaming table with Python](<02_Create_a_materialized_view_or_stre.md>)
3. [Load data from object storage](<03_Load_data_from_object_storage.md>)
4. [Query materialized views and streaming tables defined in your pipeline](<04_Query_materialized_views_and_strea.md>)
5. [Create tables in a `for` loop](<05_Create_tables_in_a_for_loop.md>)
