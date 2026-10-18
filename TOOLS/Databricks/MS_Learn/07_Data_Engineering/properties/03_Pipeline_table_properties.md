---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/properties/03_Pipeline_table_properties"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline properties reference - Pipeline table properties

[← Pipeline configurations](<02_Pipeline_configurations.md>) · [Pipelines trigger interval →](<04_Pipelines_trigger_interval.md>) · section 3/5 of [Pipeline properties reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Reference for Lakeflow pipelines configuration settings, table properties, trigger intervals, and cluster attributes that are not user-settable.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/properties](https://learn.microsoft.com/en-us/azure/databricks/ldp/properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In addition to the table properties supported by [Delta Lake](<../../21_Tables/table_properties/_index.md>), you can set the following table properties.

- **`pipelines.autoOptimize.zOrderCols`**

  Default: None

  An optional string containing a comma-separated list of column names to z-order this table by. For example, `pipelines.autoOptimize.zOrderCols = "year,month"`

  Databricks recommends liquid clustering instead of Z-ordering for optimizing data layout in pipeline tables. To let Databricks select and maintain the clustering columns automatically, use `CLUSTER BY AUTO` (`cluster_by_auto=True` in Python). See [Use liquid clustering for tables](<../../21_Tables/clustering/_index.md>).

  *Lakeflow pipelines only*
- **`pipelines.reset.allowed`**

  Default: `true`

  Controls whether a full refresh is allowed for this table.

  *Available in SDP as `pipelines.reset.allowed`*
- **`pipelines.autoOptimize.managed`**

  Default: `true`

  Enables or disables automatically scheduled optimization of this table.

  For pipelines managed by [predictive optimization](<../../21_Tables/predictive_optimization/_index.md>), this property is not used.

  *Lakeflow pipelines only*
