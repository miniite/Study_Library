---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/06_presets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - presets

[← permissions](<05_permissions.md>) · [python →](<07_python.md>) · section 6/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Defines bundle deployment presets. For more information, see [Custom presets](<../deployment_modes.md#presets>).

Unless an exception is specified for a preset, if both `mode` and `presets` are set, presets override the default mode behavior, and settings of individual resources override the presets.

| Preset | Description |
| --- | --- |
| `artifacts_dynamic_version` | Whether to dynamically update the version of `whl` artifacts during deployment. Valid values are `true` or `false`. If the top-level [artifacts.dynamic\_version configuration setting](#artifacts) is specified, it overrides this preset. *Added in Databricks CLI version 0.256.0* |
| `jobs_max_concurrent_runs` | The number of maximum allowed concurrent runs for jobs. |
| `name_prefix` | The prefix string to prepend to resource names. |
| `pipelines_development` | Whether pipeline deployments should be locked in development mode. Valid values are `true` or `false`. |
| `source_linked_deployment` | Whether resources created during deployment point to source files in the workspace instead of their workspace copies. *Added in Databricks CLI version 0.236.0* |
| `tags` | A set of key:value tags that apply to all resources that support tags, which includes jobs and experiments. Declarative Automation Bundles don't support tags for the `schema` resource. |
| `trigger_pause_status` | A pause status to apply to all triggers and schedules. Valid values are `PAUSED` or `UNPAUSED`. If `mode` is set to `development`, `trigger_pause_status` is always `PAUSED`. |
