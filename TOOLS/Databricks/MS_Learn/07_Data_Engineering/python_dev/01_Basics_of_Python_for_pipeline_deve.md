---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/python_dev/01_Basics_of_Python_for_pipeline_deve"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop pipeline code with Python - Basics of Python for pipeline development

[← overview](<_index.md>) · [Create a materialized view or streaming table with Python →](<02_Create_a_materialized_view_or_stre.md>) · section 1/5 of [Develop pipeline code with Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Write Lakeflow pipelines code in Python with `pyspark.pipelines`: define materialized views and streaming tables as decorated functions that return DataFrames.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Python code that creates pipeline datasets must return DataFrames.

All Lakeflow pipelines Python APIs are implemented in the `pyspark.pipelines` module. Your pipeline code implemented with Python must explicitly import the `pipelines` module at the top of Python source. In our examples, we use the following import command, and use `dp` in examples to refer to `pipelines`.

```python
from pyspark import pipelines as dp
```

Note

Apache Spark™ includes **declarative pipelines** beginning in Spark 4.1, available through the `pyspark.pipelines` module. The Databricks Runtime extends these open-source capabilities with additional APIs and integrations for managed production use.

Code written with the open source `pipelines` module runs without modification on Azure Databricks. The following features are not part of Apache Spark:

- `dp.create_auto_cdc_flow`
- `dp.create_auto_cdc_from_snapshot_flow`
- `@dp.expect(...)`

Pipeline reads and writes default to the catalog and schema specified during pipeline configuration. See [Set the target catalog and schema](<../target_schema.md>).

Pipeline-specific Python code differs from other types of Python code in one critical way: Python pipeline code does not directly call the functions that perform data ingestion and transformation to create datasets. Instead, Lakeflow pipelines interpret the decorator functions from the `dp` module in all source code files configured in a pipeline and build a dataflow graph.

You can also apply `@dp.materialized_view` and `@dp.table` outside a pipeline, in a notebook on serverless general compute, to define a standalone materialized view or streaming table. See [Define tables with the pipelines decorators](<../../09_Data_warehousing/using_python/_index.md>).

Important

To avoid unexpected behavior when your pipeline runs, do not include code that might have side effects in your functions that define datasets. To learn more, see the [Python reference](<../python_ref.md#considerations>).
