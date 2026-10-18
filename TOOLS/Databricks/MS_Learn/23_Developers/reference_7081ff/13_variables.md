---
id: "TOOLS/Databricks/MS_Learn/23_Developers/reference_7081ff/13_variables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configuration reference - variables

[← targets](<12_targets.md>) · [workspace →](<14_workspace.md>) · section 13/15 of [Configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/15)** - Configuration reference for databricks.yml
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Defines a custom variable for the bundle. For each variable, set an optional description, default value, whether the custom variable is a complex type, or lookup to retrieve an ID value, using the following format:

```yaml
variables:
  <variable-name>:
    description: <variable-description>
    default: <optional-default-value>
    type: <optional-type-value> # "complex" is the only valid value
    lookup:
      <optional-object-type>: <optional-object-name>
```

Note

Variables are assumed to be of type `string`, unless `type` is set to `complex`. See [Define a complex variable](<../variables/_index.md>).

To reference a custom variable within bundle configuration, use the substitution `${var.<variable_name>}`.

For more information on custom variables and substitutions, see [Substitutions and variables in Declarative Automation Bundles](<../variables/_index.md>).

| Key | Type | Description |
| --- | --- | --- |
| `default` | Any | The default value for the variable. |
| `description` | String | The description of the variable. |
| `lookup` | Map | The name of the `alert`, `cluster_policy`, `cluster`, `dashboard`, `instance_pool`, `job`, `metastore`, `pipeline`, `query`, `service_principal`, or `warehouse` object for which to retrieve an ID. See [variables.*name*.lookup](#variablesnamelookup). |
| `type` | String | The type of the variable, simple or complex. Only set this key if the variable is complex. Valid values: `complex`. |

### variables.*name*.lookup

**`Type: Map`**

The name of the alert, cluster\_policy, cluster, dashboard, instance\_pool, job, metastore, pipeline, query, service\_principal, or warehouse object for which to retrieve an ID. For information about using lookup, see [Retrieve an object's ID value](<../variables/_index.md>).

| Key | Type | Description |
| --- | --- | --- |
| `alert` | String | The name of the alert for which to retrieve an ID. |
| `cluster` | String | The name of the cluster for which to retrieve an ID. |
| `cluster_policy` | String | The name of the cluster\_policy for which to retrieve an ID. |
| `dashboard` | String | The name of the dashboard for which to retrieve an ID. |
| `instance_pool` | String | The name of the instance\_pool for which to retrieve an ID. |
| `job` | String | The name of the job for which to retrieve an ID. |
| `metastore` | String | The name of the metastore for which to retrieve an ID. |
| `notification_destination` | String | The name of the notification\_destination for which to retrieve an ID. *Added in Databricks CLI version 0.236.0* |
| `pipeline` | String | The name of the pipeline for which to retrieve an ID. |
| `query` | String | The name of the query for which to retrieve an ID. |
| `service_principal` | String | The name of the service\_principal for which to retrieve an ID. |
| `warehouse` | String | The name of the warehouse for which to retrieve an ID. |
