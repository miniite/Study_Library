---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/parameters/01_What_are_pipeline_parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use parameters with pipelines - What are pipeline parameters?

[← overview](<_index.md>) · [Define pipeline parameters →](<02_Define_pipeline_parameters.md>) · section 1/6 of [Use parameters with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Parameterize Lakeflow pipeline code so a single pipeline can run against different catalogs, schemas, or tables without editing the source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters](https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pipeline parameters are key-value pairs that you can:

- Declare as defaults in pipeline settings.
- Override when starting an update from the pipeline UI, the [Start update API](https://docs.databricks.com/api/workspace/pipelines/startupdate), or the **Run with different settings** dialog.
- Override on the pipeline task in a job, with optional pushdown of [job-level parameters](<../job_parameters.md>).
- Reference from SQL source code using the [named parameter](<../../09_Data_warehousing/query_parameters.md>) syntax.

Parameter values are always strings. Keys can contain alphanumeric characters, underscores (`_`), hyphens (`-`), and periods (`.`).

Pipeline parameters and the **Configuration** field serve different purposes:

| Use **Parameters** for... | Use **Configuration** for... |
| --- | --- |
| Values that change between updates (target catalog, source path, date range). | Spark configuration that controls pipeline behavior (`pipelines.enzyme.enabled`, `pipelines.clusterLabelsV2Enabled`). |
| Values you want pushed down from a job or task. | Static, structural pipeline properties. |
| Values you reference in SQL with named parameter syntax. | Values you reference with `${key}` syntax in SQL or `spark.conf.get("key")` in Python. |
