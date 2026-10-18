---
id: "TOOLS/Databricks/MS_Learn/18_Compute/dependencies/03_Use_AI_Runtime_serverless_GPU"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure the serverless environment - Use AI Runtime (serverless GPU)

[← Add dependencies to the notebook](<02_Add_dependencies_to_the_notebook.md>) · [Use high memory serverless compute →](<04_Use_high_memory_serverless_compute.md>) · section 3/7 of [Configure the serverless environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to manage the environment, dependencies, memory size, and serverless usage policy in your serverless notebooks and job tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Follow these steps to configure AI Runtime, powered by serverless GPU compute, on your Azure Databricks notebook:

1. From a notebook, click the compute drop-down menu at the top and select **Serverless GPU**.
2. Click the ![Environment icon.](<../../_media/slidersicon_6a6c6b_48efa1.svg>) to open the **Environment** side pane.
3. Select **A10** from the **Accelerator** field.
4. Under **Base environment**, select **Standard** for the default environment or **AI** for the AI-optimized environment with pre-installed machine learning (ML) libraries.
5. Click **Apply** and then **Confirm** that you want to apply AI Runtime to your notebook environment.

For more details, see [AI Runtime](<../../15_Machine_learning/ai_runtime.md>).
