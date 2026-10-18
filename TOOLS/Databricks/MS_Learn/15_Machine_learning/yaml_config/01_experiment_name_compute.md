---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/yaml_config/01_experiment_name_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workload YAML reference - experiment\_name + compute

[← overview](<_index.md>) · [environment →](<02_environment.md>) · section 1/4 of [Workload YAML reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Reference for AI Runtime workload YAML configurations used with the Databricks CLI, including compute, environment, code, and run fields.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## experiment\_name

**Type:** String

Required. The `experiment_name` key is the MLflow experiment name.

If an experiment with this name does not exist, AI Runtime creates it. Otherwise, AI Runtime adds the new run to the existing experiment.

**Type:** Map

Required. The `compute` object defines the accelerator configuration.

| Key | Type | Description |
| --- | --- | --- |
| `accelerator_type` | string | Required. An accelerator type accepted by the CLI and available in the workspace. Matching is case-sensitive. |
| `num_accelerators` | integer | Required. A positive accelerator count supported for the selected accelerator type. |
| `pool_id` | string | The ID for provisioned GPU capacity. |
| `priority_class` | string | The scheduling priority for workloads using provisioned GPU capacity. Accepted values are `BEST_EFFORT`, `NORMAL`, and `CRITICAL`. Requires `pool_id`. |

Accelerator types and counts depend on the workspace, cloud, and region. For hardware selection and availability, see  [Hardware options](<../overview.md#hardware-options>).

## command

**Type:** String

Required. The `command` key contains a nonempty shell command or script. Paths in the command refer to remote file paths in the workload container. When `code_source` is set, `$CODE_SOURCE_PATH` contains the absolute path to the extracted code.
