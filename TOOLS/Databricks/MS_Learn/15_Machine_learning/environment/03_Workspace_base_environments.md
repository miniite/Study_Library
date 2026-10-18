---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/environment/03_Workspace_base_environments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up your environment - Workspace base environments

[← Install additional packages](<02_Install_additional_packages.md>) · [Environment caching and custom modules →](<04_Environment_caching_and_custom_mod.md>) · section 3/4 of [Set up your environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - AI Runtime offers two managed Python environments for serverless GPU compute: a minimal Standard environment and a Databricks AI environment pre-loaded with PyTorch, Transformers, and other ML frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A workspace admin can build a [workspace base environment](<../../25_Administration/base_environment/_index.md>) for serverless GPU compute, which makes it available to all users in the workspace through the **Base environment** drop-down menu. For details, see [Build for serverless GPU compute (AI Runtime)](<../../25_Administration/base_environment/04_Add_a_base_environment_to_your_wor.md#build-for-serverless-gpu-compute-ai-runtime>).

To use a base environment in a scheduled workload, reference it by its identifier in the `environments` block of a job or bundle. For example, this Declarative Automation Bundles task selects the Databricks AI environment:

```yaml
resources:
  jobs:
    train:
      tasks:
        - task_key: train
          environment_key: default
      environments:
        - environment_key: default
          spec:
            base_environment: databricks_ai_v6
```

For a complete job example, see  [Schedule with the Jobs API and Declarative Automation Bundles](<../connecting.md#jobs-and-dabs>).
