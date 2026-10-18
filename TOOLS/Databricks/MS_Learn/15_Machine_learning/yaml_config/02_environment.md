---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/yaml_config/02_environment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workload YAML reference - environment

[← experiment\_name + compute](<01_experiment_name_compute.md>) · [code\_source →](<03_code_source.md>) · section 2/4 of [Workload YAML reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Reference for AI Runtime workload YAML configurations used with the Databricks CLI, including compute, environment, code, and run fields.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Type:** Map

The `environment` object selects a managed environment with optional dependencies or a custom Unity Catalog image.

| Key | Type | Description |
| --- | --- | --- |
| `version` | string or integer | A numeric [environment version](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/), such as `6`, or a Databricks AI environment identifier, such as `databricks_ai_v6`. A `databricks_ai_v` identifier requires version 5 or above. If omitted, the CLI uses the current AI Runtime default. |
| `dependencies` | list of strings | Package specifications passed to the serverless environment. Defaults to no additional dependencies. |
| `unity_catalog_image` | string | A custom image in the format `<catalog>.<schema>.<image>:<tag>`. Mutually exclusive with `version` and `dependencies`. For setup instructions, see [Use custom Docker images with AI Runtime](<../docker_images/_index.md>). |

For guidance about selecting and extending an environment, see [Set up your environment](<../environment/_index.md>).

##### Managed environment example

```yaml
environment:
  version: 6
  dependencies:
    - torch
```

To use a custom image instead of a managed environment, specify only `unity_catalog_image`:

##### Custom image example

```yaml
environment:
  unity_catalog_image: main.ml.training:v1
```
