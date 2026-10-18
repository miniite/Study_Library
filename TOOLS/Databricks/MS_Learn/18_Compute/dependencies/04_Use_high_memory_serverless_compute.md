---
id: "TOOLS/Databricks/MS_Learn/18_Compute/dependencies/04_Use_high_memory_serverless_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure the serverless environment - Use high memory serverless compute

[← Use AI Runtime (serverless GPU)](<03_Use_AI_Runtime_serverless_GPU.md>) · [Select a serverless usage policy →](<05_Select_a_serverless_usage_policy.md>) · section 4/7 of [Configure the serverless environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to manage the environment, dependencies, memory size, and serverless usage policy in your serverless notebooks and job tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

If you run into out-of-memory errors in your notebook, configure the notebook to use a higher memory size. This memory size setting increases the size of the REPL memory used when running code in the notebook. It doesn't affect the memory size of the Spark session. Serverless usage with high memory has a higher DBU emission rate than standard memory.

The available memory options are:

- **Standard**: 16 GB total memory.
- **High**: 32 GB total memory.

To configure the notebook's memory setting:

1. In the notebook UI, click the **Environment** side pane ![environment](<../../_media/serverless_environment_icon_aaba6b_b87a17.png>).
2. Under **Memory**, select **High memory**.
3. Click **Apply**.

This memory setting also applies to notebook job tasks that run using the notebook's memory preferences. Updating the memory preference in the notebook affects the next job run.
