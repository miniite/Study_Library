---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/30_instance_pool"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - instance\_pool

[← genie\_space](<29_genie_space.md>) · [instance\_pool - instance\_pool.aws\_attributes →](<31_instance_pool_instance_pool_aws_at.md>) · section 30/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 30/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The instance\_pool resource allows you to define [instance pools](https://docs.databricks.com/api/workspace/instancepools/create) in a bundle. An instance pool keeps a set of idle, ready-to-use cloud instances so that clusters attached to the pool start and scale faster. For information about instance pools, see [Connect to pools](https://learn.microsoft.com/en-us/azure/databricks/compute/pool-).

Instance pools are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.instance\_pools](https://databricks.github.io/cli/python/databricks.bundles.instance_pools.html).

Note

Using Declarative Automation Bundles to define instance pools is only supported if you are using the [direct deployment engine](<../direct.md>).

*Added in Databricks CLI version 1.9.0*

```yaml
instance_pools:
  <instance_pool-name>:
    <instance_pool-field-name>: <instance_pool-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `aws_attributes` | Map | Attributes related to instance pools running on Amazon Web Services. If not specified at pool creation, a set of default values is used. See [instance\_pool.aws\_attributes](#instance_pool-aws_attributes). *Added in Databricks CLI version 1.9.0* |
| `azure_attributes` | Map | Attributes related to instance pools running on Azure. If not specified at pool creation, a set of default values is used. See [instance\_pool.azure\_attributes](#instance_pool-azure_attributes). *Added in Databricks CLI version 1.9.0* |
| `custom_tags` | Map | Additional tags for pool resources. Databricks tags all pool resources (for example, AWS instances and EBS volumes) with these tags in addition to `default_tags`. Databricks allows at most 45 custom tags. *Added in Databricks CLI version 1.9.0* |
| `disk_spec` | Map | The specification of the disks to attach to all Spark containers. See [instance\_pool.disk\_spec](#instance_pool-disk_spec). *Added in Databricks CLI version 1.9.0* |
| `enable_elastic_disk` | Boolean | Autoscaling local storage: when enabled, instances in this pool dynamically acquire additional disk space when their Spark workers are running low on disk space. In AWS, this feature requires specific AWS permissions to function correctly. *Added in Databricks CLI version 1.9.0* |
| `gcp_attributes` | Map | Attributes related to instance pools running on Google Cloud Platform. If not specified at pool creation, a set of default values is used. See [instance\_pool.gcp\_attributes](#instance_pool-gcp_attributes). *Added in Databricks CLI version 1.9.0* |
| `idle_instance_autotermination_minutes` | Integer | Automatically terminates the extra instances in the pool cache after they are inactive for this time in minutes, if the `min_idle_instances` requirement is already met. If not set, the extra pool instances are automatically terminated after a default timeout. If specified, the threshold must be between `0` and `10000` minutes. Set this value to `0` to instantly remove idle instances from the cache if the minimum cache size can still be held. *Added in Databricks CLI version 1.9.0* |
| `instance_pool_name` | String | Required. The pool name. The pool name must be unique, and its length must be between 1 and 100 characters. *Added in Databricks CLI version 1.9.0* |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 1.9.0* |
| `max_capacity` | Integer | The maximum number of outstanding instances to keep in the pool, including both instances used by clusters and idle instances. Clusters that require further instance provisioning fail during upsize requests. *Added in Databricks CLI version 1.9.0* |
| `min_idle_instances` | Integer | The minimum number of idle instances to keep in the instance pool. *Added in Databricks CLI version 1.9.0* |
| `node_type_flexibility` | Map | Flexible node type configuration for the pool. See [instance\_pool.node\_type\_flexibility](#instance_pool-node_type_flexibility). *Added in Databricks CLI version 1.9.0* |
| `node_type_id` | String | Required. This field encodes, through a single value, the resources available to each of the Spark nodes in the clusters that use this pool. For example, the Spark nodes can be provisioned and optimized for memory or compute intensive workloads. A list of available node types can be retrieved by using the [List node types API](https://docs.databricks.com/api/workspace/clusters/listnodetypes). *Added in Databricks CLI version 1.9.0* |
| `permissions` | Sequence | The instance pool permissions. Allowed levels are `CAN_MANAGE` and `CAN_ATTACH_TO`. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). *Added in Databricks CLI version 1.9.0* |
| `preloaded_docker_images` | Sequence | The custom Docker images to preload on the pool instances. See [instance\_pool.preloaded\_docker\_images](#instance_pool-preloaded_docker_images). *Added in Databricks CLI version 1.9.0* |
| `preloaded_spark_versions` | Sequence | A list containing at most one preloaded Spark image version for the pool. Pool-backed clusters started with the preloaded Spark version start faster. A list of available Spark versions can be retrieved by using the [List available Spark versions API](https://docs.databricks.com/api/workspace/clusters/sparkversions). *Added in Databricks CLI version 1.9.0* |
| `remote_disk_throughput` | Integer | The configurable throughput, in MB per second, for the remote disk. Currently only supported for GCP `HYPERDISK_BALANCED` types. *Added in Databricks CLI version 1.9.0* |
| `total_initial_remote_disk_size` | Integer | The total initial volume size, in GB, of the remote disks. Currently only supported for GCP `HYPERDISK_BALANCED` types. *Added in Databricks CLI version 1.9.0* |
