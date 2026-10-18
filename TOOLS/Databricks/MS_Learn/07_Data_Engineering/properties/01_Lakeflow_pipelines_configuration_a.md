---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/properties/01_Lakeflow_pipelines_configuration_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/properties"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline properties reference - Lakeflow pipelines configuration and Apache Spark™ Declarative Pipelines + How to set properties

[← overview](<_index.md>) · [Pipeline configurations →](<02_Pipeline_configurations.md>) · section 1/5 of [Pipeline properties reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Reference for Lakeflow pipelines configuration settings, table properties, trigger intervals, and cluster attributes that are not user-settable.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/properties](https://learn.microsoft.com/en-us/azure/databricks/ldp/properties); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Lakeflow pipelines configuration and Apache Spark™ Declarative Pipelines

Lakeflow pipelines are built on Apache Spark™ Declarative Pipelines (SDP). The pipeline configuration is largely a superset of the SDP project specification. Differences in the properties usage between SDP and Lakeflow pipelines are noted. For a comparison of the capabilities that Lakeflow pipelines and SDP share, see [Apache Spark Declarative Pipelines](<../spark_declarative_pipelines.md>).

You set most pipeline properties in one of the following ways:

- **Pipeline JSON or YAML**: Add the property to the pipeline specification, either in the pipeline settings UI or in a Declarative Automation Bundles configuration file. Pipeline-level settings such as `catalog`, `channel`, and `edition` are set this way.
- **The `configuration` object**: Spark configuration properties (properties prefixed with `pipelines.`) can be set for the entire pipeline by adding them to the `configuration` object in the pipeline specification. See [Configure pipelines](<../configure_pipeline/_index.md>).
- **SQL**: In a SQL source file, set a Spark configuration property for the datasets that follow it with `SET`.
- **Python**: In a Python source file, set a Spark configuration property on an individual dataset with the `spark_conf` argument of the dataset decorator.

Setting a property in SQL or Python applies it at the dataset level, which overrides the pipeline-level value from the `configuration` object. Not every property supports every method: pipeline-level settings can only be set in the specification, while Spark configuration properties can be set at either the pipeline or dataset level.
