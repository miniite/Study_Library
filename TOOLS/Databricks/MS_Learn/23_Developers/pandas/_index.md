---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pandas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/pandas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# pandas user-defined functions

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/udf/pandas)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create and use pandas user-defined functions in Python code in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/pandas](https://learn.microsoft.com/en-us/azure/databricks/udf/pandas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A pandas user-defined function (UDF)—also known as vectorized UDF—is a user-defined function that uses
[Apache Arrow](https://arrow.apache.org/) to transfer data and pandas to work with the data. pandas UDFs allow
vectorized operations that can increase performance up to 100x compared to row-at-a-time [Python UDFs](<../python_e51cb7/_index.md>).

For background information, see the blog post
[New Pandas UDFs and Python Type Hints in the Upcoming Release of Apache Spark 3.0](https://databricks.com/blog/2020/05/20/new-pandas-udfs-and-python-type-hints-in-the-upcoming-release-of-apache-spark-3-0.html).

You define a pandas UDF using the keyword `pandas_udf` as a decorator and wrap the function with a [Python type hint](https://www.python.org/dev/peps/pep-0484/).
This article describes the different types of pandas UDFs and shows how to use pandas UDFs with type hints.

## Sections (read in order)

1. [Series to Series UDF](<01_Series_to_Series_UDF.md>)
2. [Iterator of Series to Iterator of Series UDF](<02_Iterator_of_Series_to_Iterator_of.md>)
3. [Iterator of multiple Series to Iterator of Series UDF](<03_Iterator_of_multiple_Series_to_Ite.md>)
4. [Series to scalar UDF](<04_Series_to_scalar_UDF.md>)
5. [Usage](<05_Usage.md>)
