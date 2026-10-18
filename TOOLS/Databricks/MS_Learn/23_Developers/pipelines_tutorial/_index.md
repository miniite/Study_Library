---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pipelines_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop pipelines with Declarative Automation Bundles

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Complete a hands-on tutorial that demonstrates how to use Declarative Automation Bundles to work with Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/pipelines-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Declarative Automation Bundles (formerly known as Databricks Asset Bundles) enable you to programmatically validate, deploy, and run Azure Databricks resources such as Lakeflow pipelines. See [What are Declarative Automation Bundles?](<../bundles_ac2b9f.md>).

This page describes how to create a bundle to programmatically manage a pipeline. See [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>). The bundle is created using the Databricks CLI [`pipelines init` command](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/reference/pipelines-commands#databricks-pipelines-init), which defines an ETL pipeline and job to run it. You then validate, deploy, and run the deployed pipeline in your Azure Databricks workspace on serverless compute.

Tip

If you have existing pipelines that were created using the Azure Databricks user interface or API that you want to move to bundles, you must define them in a bundle's configuration files. Databricks recommends that you first create a bundle using the steps below, then add configuration and other sources to the bundle. See [Retrieve an existing pipeline definition using the UI](<../migrate_resources/_index.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1: Set up authentication](<02_Step_1_Set_up_authentication.md>)
3. [Step 3: Explore the bundle](<03_Step_3_Explore_the_bundle.md>)
4. [Step 5: Deploy the pipeline to the remote workspace](<04_Step_5_Deploy_the_pipeline_to_the.md>)
5. [Step 6: Run the deployed pipeline](<05_Step_6_Run_the_deployed_pipeline.md>)
