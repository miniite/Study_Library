---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/source_controlled"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/source-controlled"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a source-controlled pipeline

**Learn page, split into 3 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/source-controlled)

<!-- explainer:start -->
> **From Microsoft Learn** - Source control a Lakeflow pipeline with Declarative Automation Bundles and Git folders to version, test, and deploy pipeline code and configuration together.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/source-controlled](https://learn.microsoft.com/en-us/azure/databricks/ldp/source-controlled); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Databricks, you can source control a pipeline and all of the code associated with it. By source controlling all files associated with your pipeline, changes to your transformation code, exploration code, and pipeline configuration are all versioned in Git and can be tested in development and confidently deployed to production.

A source-controlled pipeline offers the following advantages:

- **Traceability**: Capture every change in Git history.
- **Testing**: Validate pipeline changes in a development workspace before promoting to a shared production workspace. Every developer has their own development pipeline on their own code branch in a Git folder and in their own schema.
- **Collaboration**: When individual development and testing is finished, code changes are pushed to the main production pipeline.
- **Governance**: Align with enterprise CI/CD and deployment standards.

Azure Databricks allows for pipelines and their source files to be source-controlled together using Declarative Automation Bundles. With bundles, pipeline configuration is source-controlled in the form of YAML configuration files alongside the Python or SQL source files of a pipeline. One bundle might have one or many pipelines, as well as other resource types, such as jobs.

Note

A bundle is not a separate extract, transform, load (ETL) framework or an alternative to Lakeflow pipelines. It is a packaging and deployment format: the project and continuous integration and continuous delivery (CI/CD) wrapper around your pipeline. Your data logic stays in Lakeflow pipelines (`@dp.table`, `CREATE STREAMING TABLE`, expectations, and `AUTO CDC`), and the bundle defines how that code is deployed to a workspace and across environments. You use both together: Lakeflow pipelines for what the pipeline does, and a bundle for how it ships.

The following steps set up a source-controlled pipeline using Declarative Automation Bundles (formerly known as Databricks Asset Bundles). For more information about bundles, see [What are Declarative Automation Bundles?](<../../23_Developers/bundles_ac2b9f.md>).

## Sections (read in order)

1. [Requirements + Create a new pipeline in a bundle](<01_Requirements_Create_a_new_pipeline.md>)
2. [Explore the pipeline bundle](<02_Explore_the_pipeline_bundle.md>)
3. [Update the pipeline](<03_Update_the_pipeline.md>)
