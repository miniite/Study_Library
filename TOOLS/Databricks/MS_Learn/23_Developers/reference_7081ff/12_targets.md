---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/12_targets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - targets

[← sync](<11_sync.md>) · [variables →](<13_variables.md>) · section 12/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Defines deployment target contexts for the bundle. Each *target* is a unique collection of artifacts, Azure Databricks workspace settings, and sometimes target-specific resource details.

The `targets` mapping consists of one or more target mappings, which must each have a unique programmatic (or logical) name. This mapping is optional but highly recommended.

The settings within the `targets` mapping take precedence over settings specified in the top-level [workspace](#workspace), [artifacts](#artifacts), and [resources](#resources) mappings.

A target can also override the values of any top-level [variables](<../variables/02_Custom_variables.md#custom-variables>).

```yaml
targets:
  <target-name>:
    <target-field-name>: <target-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `artifacts` | Map | The artifacts to include in the target deployment. See [artifacts](#artifacts). |
| `bundle` | Map | The bundle attributes when deploying to this target. See [bundle](#bundle). |
| `cluster_id` | String | The ID of the cluster to use for this target. |
| `compute_id` | String | Deprecated. The ID of the compute to use for this target. |
| `default` | Boolean | Whether this target is the default target. See [targets.*name*.default](#targets-name-default). |
| `git` | Map | The Git version control settings for the target. See [git](#git). |
| `mode` | String | The deployment mode for the target. Valid values are `development` or `production`. See [targets.*name*.mode](#mode) and [Declarative Automation Bundles deployment modes](<../deployment_modes.md>). |
| `permissions` | Sequence | The permissions for deploying and running the bundle in the target. See [permissions](#permissions). |
| `presets` | Map | The deployment presets for the target. See [targets.*name*.presets](#presets). |
| `resources` | Map | The resource definitions for the target. See [resources](#resources). |
| `run_as` | Map | The identity to use to run the bundle. See [run\_as](#run_as) and [Specify a run identity for a Declarative Automation Bundles workflow](<../run_as.md>). |
| `sync` | Map | The local paths to sync to the target workspace when a bundle is run or deployed. See [sync](#sync). |
| `variables` | Map | The custom variable definitions for the target. See [variables](#variables). |
| `workspace` | Map | The Databricks workspace for the target. See [workspace](#workspace). |

### targets.*name*.default

To specify a target default for bundle commands, set the `default` mapping to `true`. For example, this target named `dev` is the default target:

```yaml
targets:
  dev:
    default: true
```

If a default target is not configured, or if you want to validate, deploy, and run jobs or pipelines within a specific target, use the `-t` option of the bundle commands.

The following commands validate, deploy, and run `my_job` within the `dev` and `prod` targets:

```bash
databricks bundle validate
databricks bundle deploy -t dev
databricks bundle run -t dev my_job
```

```bash
databricks bundle validate
databricks bundle deploy -t prod
databricks bundle run -t prod my_job
```

The following example declares two targets. The first target has the name `dev` and is the default target used when no target is specified for bundle commands. The second target has the name `prod` and is used only when this target is specified for bundle commands.

```yaml
targets:
  dev:
    default: true
  prod:
    workspace:
      host: https://<production-workspace-url>
```

### targets.*name*.mode

To facilitate easy development and CI/CD best practices, Declarative Automation Bundles provides deployment modes for targets that set default behaviors for pre-production and production workflows. Some behaviors are also configurable using [targets.*name*.presets](#presets).

For details, see [Declarative Automation Bundles deployment modes](<../deployment_modes.md>).

Tip

To set run identities for bundles, you can specify `run_as` for each target, as described in [Specify a run identity for a Declarative Automation Bundles workflow](<../run_as.md>).

To specify that a target is treated as a development target, add the `mode` mapping set to `development`. To specify that a target is treated as a production target, add the `mode` mapping set to `production`. For example, this target named `prod` is treated as a production target:

```yaml
targets:
  prod:
    mode: production
```

### targets.*name*.presets

You can customize some of the target deployment [`mode`](#mode) behaviors using the `presets` mapping.

For a list of available presets, see [Custom presets](<../deployment_modes.md#presets>).

The following example shows a customized production target that prefixes and tags all production resources:

```yaml
targets:
  prod:
    mode: production
    presets:
      name_prefix: 'production_' # prefix all resource names with production_
      tags:
        prod: true
```
