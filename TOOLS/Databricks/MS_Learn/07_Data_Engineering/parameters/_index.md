---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use parameters with pipelines

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters)

<!-- explainer:start -->
> **From Microsoft Learn** - Parameterize Lakeflow pipeline code so a single pipeline can run against different catalogs, schemas, or tables without editing the source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters](https://learn.microsoft.com/en-us/azure/databricks/ldp/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pipeline parameters let you reuse the same pipeline source code across environments or datasets. For example, you can run the same transformations against `dev` and `prod` catalogs, or ingest from a different source path on each run. You define parameters on the pipeline (or override them when starting an update) and reference them from your SQL source code.

Pipeline parameters are available to SQL source code only. To parameterize Python source code in a pipeline, use the **Configuration** field as described in [Reference parameters using the configuration field](#configuration-field). Configuration is also used to set Spark configuration values that pipelines read at runtime. For details on the Spark configuration settings, see [Pipeline properties reference](<../properties/_index.md>).

## Sections (read in order)

1. [What are pipeline parameters?](<01_What_are_pipeline_parameters.md>)
2. [Define pipeline parameters](<02_Define_pipeline_parameters.md>)
3. [Reference parameters in SQL source code](<03_Reference_parameters_in_SQL_source.md>)
4. [Pipeline parameters in Lakeflow Jobs](<04_Pipeline_parameters_in_Lakeflow_Jo.md>)
5. [Caveats and known limitations](<05_Caveats_and_known_limitations.md>)
6. [Reference parameters using the configuration field](<06_Reference_parameters_using_the_con.md>)
