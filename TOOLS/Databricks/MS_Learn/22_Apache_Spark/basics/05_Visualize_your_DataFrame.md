---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/basics/05_Visualize_your_DataFrame"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PySpark basics - Visualize your DataFrame

[← Transform data with DataFrames](<04_Transform_data_with_DataFrames.md>) · [Save your data →](<06_Save_your_data.md>) · section 5/6 of [PySpark basics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Discover everything you need to know to quickly start using PySpark.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics](https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To visualize a DataFrame in a notebook, click the **+** sign next to table on the top left of the DataFrame, then select **Visualization** to add one or more charts based on your DataFrame. For details on visualizations, see [Visualizations in Databricks notebooks and SQL editor](<../../06_Data_guides/visualizations.md>).

```python
display(df_order)
```

To perform additional visualizations, Databricks recommends using pandas API for Spark. The `.pandas_api()` allows you to cast to the corresponding pandas API for a Spark DataFrame. For more information, see [Pandas API on Spark](<../pandas_on_spark.md>).
