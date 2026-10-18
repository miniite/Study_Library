---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/yaml_config"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workload YAML reference

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for AI Runtime workload YAML configurations used with the Databricks CLI, including compute, environment, code, and run fields.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page describes the workload YAML fields accepted by `databricks air run`. For command syntax and flags, see [databricks air run](<../air_commands.md#databricks-air-run>). To submit a workload, see [Databricks CLI quickstart for AI Runtime](<../quickstart.md>).

Every workload requires [`experiment_name`](#experiment-name), [`compute`](#compute), and [`command`](#command).

##### Example

The following example shows a sample workload configuration:

```yaml
experiment_name: my-training
compute:
  accelerator_type: GPU_1xA10
  num_accelerators: 1
environment:
  version: 6
  dependencies:
    - torch
code_source:
  root_path: .
command: python $CODE_SOURCE_PATH/train.py
```

## Sections (read in order)

1. [experiment\_name + compute](<01_experiment_name_compute.md>)
2. [environment](<02_environment.md>)
3. [code\_source](<03_code_source.md>)
4. [permissions](<04_permissions.md>)
