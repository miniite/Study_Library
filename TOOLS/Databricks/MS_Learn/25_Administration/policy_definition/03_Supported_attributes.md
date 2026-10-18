---
id: "TOOLS/Databricks/MS_Learn/25_Administration/policy_definition/03_Supported_attributes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute policy reference - Supported attributes

[← Configure policy definitions using UI elements](<02_Configure_policy_definitions_using.md>) · [Supported policy types →](<04_Supported_policy_types.md>) · section 3/6 of [Compute policy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn about the available attributes you can use when defining a compute policy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-definition); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Policies support all attributes controlled with the [Clusters API](https://docs.databricks.com/api/workspace/clusters). The type of restrictions you can place on attributes may vary per setting based on their type and relation to the UI elements. You cannot use policies to define compute permissions.

You can also use policies to set the max DBUs per hour and cluster type. See [Virtual attribute paths](#virtual).

The following table lists the supported policy attribute paths:

| Attribute path | Type | Description |
| --- | --- | --- |
| `autoscale.max_workers` | optional number | When hidden, removes the maximum worker number field from the UI. |
| `autoscale.min_workers` | optional number | When hidden, removes the minimum worker number field from the UI. |
| `autotermination_minutes` | number | A value of 0 represents no auto termination. When hidden, removes the auto termination checkbox and value input from the UI. |
| `azure_attributes.availability` | string | Controls whether the compute usage uses on-demand or spot instances (`SPOT_AZURE`, `ON_DEMAND_AZURE`, or `SPOT_WITH_FALLBACK_AZURE`). |
| `azure_attributes.capacity_reservation_group` | string | The resource ID of the [Azure capacity reservation group](<../../18_Compute/configure/10_Advanced_settings.md#azure-capacity-reservation-group>) that compute VMs launch against. Supported only in workspaces that use [VNet injection](<../../26_Security_compliance/vnet_inject/_index.md>), and only with on-demand instances (`ON_DEMAND_AZURE`). |
| `azure_attributes.first_on_demand` | number | Controls how many cluster nodes use on-demand instances, starting with the driver node. For example, a value of `1` sets the driver node to on-demand. A value of `2` sets the driver node and one worker node to on-demand. |
| `azure_attributes.spot_bid_max_price` | number | Controls the maximum price for Azure spot instances. |
| `cluster_log_conf.path` | string | The destination URL of the log files. |
| `cluster_log_conf.type` | string | The type of log destination. `DBFS` and `VOLUMES` are the only acceptable values. |
| `cluster_name` | string | The cluster name. |
| `custom_tags.*` | string | Control specific tag values by appending the tag name, for example: `custom_tags.<mytag>`. |
| `data_security_mode` | string | Sets the access mode of the cluster. Unity Catalog requires `SINGLE_USER` or `USER_ISOLATION` (**Standard** access mode in the UI). A value of `NONE` means no security features are enabled. |
| `docker_image.basic_auth.password` | string | The password for the Databricks Container Services image basic authentication. |
| `docker_image.basic_auth.username` | string | The user name for the Databricks Container Services image basic authentication. |
| `docker_image.url` | string | Controls the Databricks Container Services image URL. When hidden, removes the Databricks Container Services section from the UI. |
| `driver_node_type_id` | optional string | When hidden, removes the driver node type selection from the UI. |
| `driver_node_type_flexibility.alternate_node_type_ids` | string | Specifies alternate node types for the driver node. Only fixed policies are supported. See [Flexible node types](#flexible-node-types). |
| `enable_local_disk_encryption` | boolean | Set to `true` to enable, or `false` to disable, encrypting disks that are locally attached to the cluster (as specified through the API). |
| `init_scripts.*.workspace.destination` `init_scripts.*.volumes.destination` `init_scripts.*.abfss.destination` `init_scripts.*.file.destination` | string | `*` refers to the index of the init script in the attribute array. See [Writing policies for array attributes](#array-attributes). |
| `instance_pool_id` | string | Controls the pool used by worker nodes if `driver_instance_pool_id` is also defined, or for all cluster nodes otherwise. If you use pools for worker nodes, you must also use pools for the driver node. When hidden, removes pool selection from the UI. |
| `driver_instance_pool_id` | string | If specified, configures different pool for the driver node than for worker nodes. If not specified, inherits `instance_pool_id`. If you use pools for worker nodes, you must also use pools for the driver node. When hidden, removes driver pool selection from the UI. |
| `is_single_node` | boolean | When set to `true`, the compute must be single node. This attribute is only supported when the user uses the [simple form](<../../18_Compute/simple_form.md>). |
| `node_type_id` | string | When hidden, removes the worker node type selection from the UI. |
| `worker_node_type_flexibility.alternate_node_type_ids` | string | Specifies alternate node types for worker nodes. Only fixed policies are supported. See [Flexible node types](#flexible-node-types). |
| `num_workers` | optional number | When hidden, removes the worker number specification from the UI. |
| `runtime_engine` | string | Determines whether the cluster uses Photon or not. Possible values are `PHOTON` or `STANDARD`. |
| `single_user_name` | string | Controls which users or groups can be assigned to the compute resource. |
| `spark_conf.*` | optional string | Controls specific configuration values by appending the configuration key name, for example: `spark_conf.spark.executor.memory`. |
| `spark_env_vars.*` | optional string | Controls specific Spark environment variable values by appending the environment variable, for example: `spark_env_vars.<environment variable name>`. |
| `spark_version` | string | The Spark image version name as specified through the API (the Databricks Runtime). You can also use special policy values that dynamically select the Databricks Runtime. See [Special policy values for Databricks Runtime selection](#dbr). |
| `use_ml_runtime` | boolean | Controls whether an ML version of the Databricks Runtime must be used. This attribute is only supported when the user uses the [simple form](<../../18_Compute/simple_form.md>). |
| `workload_type.clients.jobs` | boolean | Defines whether the compute resource can be used for jobs. See [Prevent compute from being used with jobs](#workload). |
| `workload_type.clients.notebooks` | boolean | Defines whether the compute resource can be used with notebooks. See [Prevent compute from being used with jobs](#workload). |

### Virtual attribute paths

This table includes two additional synthetic attributes supported by policies. If you use the new policy form, these attributes can be set in the **Advanced options** section.

| Attribute path | Type | Description |
| --- | --- | --- |
| `dbus_per_hour` | number | Calculated attribute representing the maximum DBUs a resource can use on an hourly basis including the driver node. This metric is a direct way to control cost at the individual compute level. Use with range limitation. |
| `cluster_type` | string | Represents the type of cluster that can be created:   - `all-purpose` for Azure Databricks all-purpose compute - `job` for job compute created by the job scheduler - `dlt` for compute created for [Lakeflow pipelines](#ldp)   Allow or block specified types of compute to be created from the policy. If the `all-purpose` value is not allowed, the policy is not shown in the all-purpose create compute UI. If the `job` value is not allowed, the policy is not shown in the create job compute UI. |

### Flexible node types

The [flexible node types](<../../18_Compute/flexible_node_types/_index.md>) attributes allow you to specify alternate node types that the compute resource can use if the primary node type is unavailable. These attributes have special policy requirements:

- Only fixed policies are supported. All other policy types are not allowed and will be rejected at policy creation time.
- An empty string in the policy maps to an empty list of alternate node types, effectively disabling flexible node types.

#### Fix to a specific list of node types

Unlike the corresponding Clusters API fields which use an array of strings, the compute policy attributes use a single string value that encodes the array of node types as a comma-separated list. For example:

```json
{
  "worker_node_type_flexibility.alternate_node_type_ids": {
    "type": "fixed",
    "value": "nodeA,nodeB"
  }
}
```

If you use the Clusters API to create a compute resource with an assigned policy, Databricks recommends not setting the `worker_node_type_flexibility` or `driver_node_type_flexibility` fields. If you do set these fields, the node types and order of the array must match the policy's comma-separated list exactly or else the compute cannot be created. For example, the policy definition from above would be set as:

```json
"worker_node_type_flexibility": {
  "alternate_node_type_ids": ["nodeA", "nodeB"]
}
```

#### Disable flexible node types

To disable flexible node types, set the value to an empty string. For example:

```json
{
  "worker_node_type_flexibility.alternate_node_type_ids": {
    "type": "fixed",
    "value": ""
  }
}
```

### Special policy values for Databricks Runtime selection

The `spark_version` attribute supports special values that dynamically map to a Databricks Runtime version based on the current set of supported Databricks Runtime versions.

The following values can be used in the `spark_version` attribute:

- `auto:latest`: Maps to the latest GA Databricks Runtime version.
- `auto:latest-ml`: Maps to the latest Databricks Runtime ML version.
- `auto:latest-lts`: Maps to the latest long-term support (LTS) Databricks Runtime version.
- `auto:latest-lts-ml`: Maps to the latest LTS Databricks Runtime ML version.
- `auto:prev-major`: Maps to the second-latest GA Databricks Runtime version. For example, if `auto:latest` is 14.2, then `auto:prev-major` is 13.3.
- `auto:prev-major-ml`: Maps to the second-latest GA Databricks Runtime ML version. For example, if `auto:latest` is 14.2, then `auto:prev-major` is 13.3.
- `auto:prev-lts`: Maps to the second-latest LTS Databricks Runtime version. For example, if `auto:latest-lts` is 13.3, then `auto:prev-lts` is 12.2.
- `auto:prev-lts-ml`: Maps to the second-latest LTS Databricks Runtime ML version. For example, if `auto:latest-lts` is 13.3, then `auto:prev-lts` is 12.2.

Note

Using these values does not make the compute auto-update when a new runtime version is released. A user must explicitly edit the compute for the Databricks Runtime version to change.
