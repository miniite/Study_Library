---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/parameters/02_Define_pipeline_parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use parameters with pipelines - Define pipeline parameters

[← What are pipeline parameters?](<01_What_are_pipeline_parameters.md>) · [Reference parameters in SQL source code →](<03_Reference_parameters_in_SQL_source.md>) · section 2/6 of [Use parameters with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Parameterize Lakeflow pipeline code so a single pipeline can run against different catalogs, schemas, or tables without editing the source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters](https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can define default parameter values in pipeline settings. When an update runs without overrides, the pipeline uses these defaults.

### Use the pipeline UI

1. In your workspace, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs and Pipelines** in the sidebar and select your pipeline.
2. Click **Settings**.
3. In the **Pipeline settings** sidebar, find the **Parameters** section and click **Edit**.
4. Add **Key** and **Value** entries, then click **Save**.

### Use the JSON or REST API

Add a `parameters` map to the pipeline's JSON definition, either in pipeline settings or when using the REST API:

```json
{
  "name": "Sales pipeline",
  "parameters": {
    "source_catalog": "dev_catalog",
    "source_schema": "sales",
    "start_date": "2026-01-01"
  }
}
```

For the full pipeline JSON reference, see [Pipeline configurations](<../properties/_index.md>).

### Use YAML or Declarative Automation Bundles

Define parameters in the `parameters` mapping of the pipeline's YAML definition, either in pipeline settings or in a Declarative Automation Bundles ([What are Declarative Automation Bundles?](<../../23_Developers/bundles_ac2b9f.md>)):

```yaml
resources:
  pipelines:
    my_pipeline:
      name: Sales pipeline
      parameters:
        source_catalog: dev_catalog
        source_schema: sales
        start_date: '2026-01-01'
```
