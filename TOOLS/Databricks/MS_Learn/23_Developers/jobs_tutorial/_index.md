---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jobs_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop a job with Declarative Automation Bundles

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Complete a hands-on tutorial that demonstrates how to use Declarative Automation Bundles to work with jobs in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Declarative Automation Bundles (formerly known as Databricks Asset Bundles), contain the artifacts you want to deploy and the settings for Azure Databricks resources such as jobs that you want to run, and enable you to programmatically validate, deploy, and run them. See [What are Declarative Automation Bundles?](<../bundles_ac2b9f.md>).

This page describes how to create a bundle to programmatically manage a job. See [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>). The bundle is created using the Declarative Automation Bundles [default bundle template for Python](<../templates/_index.md>), which consists of a notebook and the definition of a job to run it. You then validate, deploy, and run the deployed job in your Azure Databricks workspace.

Tip

If you have existing jobs that were created using the Lakeflow Jobs user interface or API that you want to move to bundles, you must define them in a bundle's configuration files. Databricks recommends that you first create a bundle using the steps below and then validate whether the bundle works. You can then add additional job definitions, notebooks, and other sources to the bundle. See [Retrieve an existing job definition using the UI](<../migrate_resources/_index.md>).

If you want to create a bundle from scratch, see [Create a bundle manually](<../manual_bundle/_index.md>).

## Sections (read in order)

1. [Requirements + Step 1: Set up authentication](<01_Requirements_Step_1_Set_up_authent.md>)
2. [Step 2: Initialize the bundle](<02_Step_2_Initialize_the_bundle.md>)
3. [Step 3: Explore the bundle](<03_Step_3_Explore_the_bundle.md>)
4. [Step 5: Deploy the bundle to the remote workspace](<04_Step_5_Deploy_the_bundle_to_the_re.md>)
5. [Step 6: Run the deployed job](<05_Step_6_Run_the_deployed_job.md>)
