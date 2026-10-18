---
id: "TOOLS/Databricks/MS_Learn/18_Compute/dependencies/05_Select_a_serverless_usage_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure the serverless environment - Select a serverless usage policy

[← Use high memory serverless compute](<04_Use_high_memory_serverless_compute.md>) · [Reset the environment dependencies →](<06_Reset_the_environment_dependencies.md>) · section 5/7 of [Configure the serverless environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to manage the environment, dependencies, memory size, and serverless usage policy in your serverless notebooks and job tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

[Serverless usage policies](<../../25_Administration/budget_policies.md>) allow your organization to apply custom tags on serverless usage for granular billing attribution.

If your workspace uses serverless usage policies, select the policy you want to apply to the notebook. If a user is assigned to only one serverless usage policy, that policy applies by default.

After connecting to serverless compute, select a policy from the **Environment** side pane:

1. In the notebook UI, click the **Environment** side pane ![environment](<../../_media/serverless_environment_icon_aaba6b_b87a17.png>).
2. Under **Serverless usage policy** select the serverless usage policy you want to apply to your notebook.
3. Click **Apply**.

After applying, all notebook usage picks up the policy's custom tags.

Note

If your notebook originates from a Git repository or does not have an assigned [serverless usage policy](<../../25_Administration/budget_policies.md>), it defaults to your last chosen serverless usage policy when it is next attached to serverless compute.

## Include the environment in source file exports

For Python notebooks, you can toggle **Include in source file exports** in the environment configuration. When enabled, the base environment and dependencies are stored in [PEP 723](https://peps.python.org/pep-0723/) format in source file exports. This helps persist the environment configuration when notebooks are stored in [Git folders](<../../23_Developers/repos.md>) or downloaded as [source files](<../../20_Notebooks/notebook_format.md#source-control-notebook-formats>).

For example, a notebook using **Standard v5** exports its environment configuration as inline metadata at the top of the file:

```python
# Databricks notebook source
# /// script
# [tool.databricks.environment]
# environment_version = "5"
# ///
print("Hello World!")
```
