---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/10_cluster"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - cluster

[← catalogs](<09_catalogs.md>) · [cluster - cluster.libraries →](<11_cluster_cluster_libraries.md>) · section 10/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The cluster resource defines a [cluster](https://docs.databricks.com/api/workspace/clusters/create).

Clusters are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.clusters](https://databricks.github.io/cli/python/databricks.bundles.clusters.html).

```yaml
clusters:
  <cluster-name>:
    <cluster-field-name>: <cluster-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `apply_policy_default_values` | Boolean | When set to true, fixed and default values from the policy will be used for fields that are omitted. When set to false, only fixed values from the policy will be applied. |
| `autoscale` | Map | Parameters needed in order to automatically scale clusters up and down based on load. See [autoscale](#cluster-autoscale). |
| `autotermination_minutes` | Integer | Automatically terminates the cluster after it is inactive for this time in minutes. If not set, this cluster will not be automatically terminated. If specified, the threshold must be between 10 and 10000 minutes. Users can also set this value to 0 to explicitly disable automatic termination. |
| `aws_attributes` | Map | Attributes related to clusters running on Amazon Web Services. If not specified at cluster creation, a set of default values will be used. See [aws\_attributes](#cluster-aws_attributes). |
| `azure_attributes` | Map | Attributes related to clusters running on Microsoft Azure. If not specified at cluster creation, a set of default values will be used. See [azure\_attributes](#cluster-azure_attributes). |
| `cluster_log_conf` | Map | The configuration for delivering spark logs to a long-term storage destination. See [cluster\_log\_conf](#cluster-cluster_log_conf). |
| `cluster_name` | String | Cluster name requested by the user. This doesn't have to be unique. If not specified at creation, the cluster name will be an empty string. |
| `custom_tags` | Map | Additional tags for cluster resources. Databricks will tag all cluster resources (e.g., AWS instances and EBS volumes) with these tags in addition to `default_tags`. |
| `data_security_mode` | String | The data governance model to use when accessing data from a cluster. Valid values include `DATA_SECURITY_MODE_AUTO`, `DATA_SECURITY_MODE_STANDARD`, `DATA_SECURITY_MODE_DEDICATED`, and `NONE`. `USER_ISOLATION` and `SINGLE_USER` are legacy aliases for `DATA_SECURITY_MODE_STANDARD` and `DATA_SECURITY_MODE_DEDICATED`, respectively. The `LEGACY_*` modes are deprecated starting with Databricks Runtime 15.0. |
| `dependency_mode` | String | (Beta) Controls the dependency configuration for the cluster. Valid values are `DEPENDENCY_MODE_ENVIRONMENTS`, `DEPENDENCY_MODE_CLUSTER_LIBRARIES`, and `DEPENDENCY_MODE_AUTO`. *Added in Databricks CLI version 1.10.0* |
| `docker_image` | Map | The custom docker image. See [docker\_image](#cluster-docker_image). |
| `driver_instance_pool_id` | String | The optional ID of the instance pool for the driver of the cluster belongs. The pool cluster uses the instance pool with id (instance\*pool\_id) if the driver pool is not assigned. |
| `driver_node_type_flexibility` | Map | Flexible node type configuration for the driver node. See [cluster.driver\_node\_type\_flexibility](#cluster-driver_node_type_flexibility). *Added in Databricks CLI version 0.285.0* |
| `driver_node_type_id` | String | The node type of the Spark driver. This field is optional. If unset, the driver node type is set to the value of `node_type_id`. This field, along with `node_type_id`, should not be set if `virtual_cluster_size` is set. If both `driver_node_type_id`, `node_type_id`, and `virtual_cluster_size` are specified, `driver_node_type_id` and `node_type_id` take precedence. |
| `enable_elastic_disk` | Boolean | Autoscaling Local Storage: when enabled, this cluster will dynamically acquire additional disk space when its Spark workers are running low on disk space. This feature requires specific AWS permissions to function correctly - refer to the User Guide for more details. |
| `enable_local_disk_encryption` | Boolean | Whether to enable LUKS on cluster VMs' local disks. |
| `gcp_attributes` | Map | Attributes related to clusters running on Google Cloud Platform. If not specified at cluster creation, a set of default values will be used. See [gcp\_attributes](#cluster-gcp_attributes). |
| `init_scripts` | Sequence | The configuration for storing init scripts. Any number of destinations can be specified. The scripts are executed sequentially in the order provided. See [init\_scripts](#cluster-init_scripts). |
| `instance_pool_id` | String | The optional ID of the instance pool to which the cluster belongs. |
| `is_single_node` | Boolean | This field can only be used when `kind = CLASSIC_PREVIEW`. When set to true, Databricks will automatically set single node related `custom_tags`, `spark_conf`, and `num_workers`. *Added in Databricks CLI version 0.237.0* |
| `kind` | String | The kind of compute described by this compute specification. *Added in Databricks CLI version 0.237.0* |
| `libraries` | Sequence | A list of libraries to install on the cluster. Installed via the Libraries API after the cluster is created. See [cluster.libraries](#cluster-libraries). *Added in Databricks CLI version 1.19.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `node_type_id` | String | This field encodes, through a single value, the resources available to each of the Spark nodes in this cluster. For example, the Spark nodes can be provisioned and optimized for memory or compute intensive workloads. A list of available node types can be retrieved by using the [List node types API](https://docs.databricks.com/api/workspace/clusters/listnodetypes). |
| `num_workers` | Integer | Number of worker nodes that this cluster should have. A cluster has one Spark Driver and `num_workers` Executors for a total of `num_workers` + 1 Spark nodes. |
| `permissions` | Sequence | The cluster permissions. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). |
| `policy_id` | String | The ID of the cluster policy used to create the cluster if applicable. |
| `remote_disk_throughput` | Integer | Remote disk throughput in bytes per second. *Added in Databricks CLI version 0.257.0* |
| `runtime_engine` | String | Determines the cluster's runtime engine, either `STANDARD` or `PHOTON`. |
| `single_user_name` | String | Single user name if data\*security\_mode is `SINGLE_USER`. |
| `spark_conf` | Map | An object containing a set of optional, user-specified Spark configuration key-value pairs. Users can also pass in a string of extra JVM options to the driver and the executors via `spark.driver.extraJavaOptions` and `spark.executor.extraJavaOptions` respectively. |
| `spark_env_vars` | Map | An object containing a set of optional, user-specified environment variable key-value pairs. |
| `spark_version` | String | The Spark version of the cluster, e.g. `3.3.x-scala2.11`. A list of available Spark versions can be retrieved by using the [List available Spark versions API](https://docs.databricks.com/api/workspace/clusters/sparkversions). |
| `ssh_public_keys` | Sequence | SSH public key contents that will be added to each Spark node in this cluster. The corresponding private keys can be used to login with the user name `ubuntu` on port `2200`. Up to 10 keys can be specified. |
| `total_initial_remote_disk_size` | Integer | If set, what the total initial volume size (in GB) of the remote disks should be. Supported for GCP. *Added in Databricks CLI version 0.257.0* |
| `use_ml_runtime` | Boolean | This field can only be used when `kind = CLASSIC_PREVIEW`. `effective_spark_version` is determined by `spark_version` (Databricks Runtime release), this field `use_ml_runtime`, and whether `node_type_id` is gpu node or not. *Added in Databricks CLI version 0.237.0* |
| `worker_node_type_flexibility` | Map | Flexible node type configuration for worker nodes. See [cluster.worker\_node\_type\_flexibility](#cluster-worker_node_type_flexibility). *Added in Databricks CLI version 0.285.0* |
| `workload_type` | Map | Cluster Attributes showing for clusters workload types. See [workload\_type](#cluster-workload_type). |
