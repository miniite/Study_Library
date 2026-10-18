---
id: "TOOLS/Databricks/MS_Learn/23_Developers/jobs_tutorial/02_Step_2_Initialize_the_bundle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop a job with Declarative Automation Bundles - Step 2: Initialize the bundle

[← Requirements + Step 1: Set up authentication](<01_Requirements_Step_1_Set_up_authent.md>) · [Step 3: Explore the bundle →](<03_Step_3_Explore_the_bundle.md>) · section 2/5 of [Develop a job with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Complete a hands-on tutorial that demonstrates how to use Declarative Automation Bundles to work with jobs in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/jobs-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Initialize a bundle using the default Python bundle project template.

1. Use your terminal or command prompt to switch to a directory on your local development machine that will contain the template's generated bundle.
2. Use the Databricks CLI to run the `bundle init` command:

   ```bash
   databricks bundle init
   ```
3. For `Template to use`, leave the default value of `default-python` by pressing `Enter`.
4. For `Unique name for this project`, leave the default value of `my_project`, or type a different value, and then press `Enter`. This determines the name of the root directory for this bundle. This root directory is created in your current working directory.
5. For `Include a job that runs a notebook`, select `yes` and press `Enter`.
6. For `Include an ETL pipeline`, select `no` and press `Enter`.
7. For `Include a stub (sample) Python package`, select `no` and press `Enter`.
8. For `Use serverless`, select `yes` and press `Enter`. This instructs the Databricks CLI to configure your bundle to run on serverless compute.
9. For `Default catalog for any tables created by this project [hive_metastore]`, enter the name of an existing Unity Catalog catalog.
10. For `Use a personal schema for each user working on this project.`, select `yes`.
