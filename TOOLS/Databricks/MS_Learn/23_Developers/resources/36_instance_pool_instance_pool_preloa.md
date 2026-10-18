---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/36_instance_pool_instance_pool_preloa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - instance\_pool - instance\_pool.preloaded\_docker\_images

[← instance\_pool - instance\_pool.node\_type\_flexibility](<35_instance_pool_instance_pool_node_t.md>) · [job →](<37_job.md>) · section 36/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 36/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Sequence`**

The custom Docker images to preload on the pool instances.

*Added in Databricks CLI version 1.9.0*

| Key | Type | Description |
| --- | --- | --- |
| `basic_auth` | Map | Basic authentication for the Docker repository. Set `username` and `password`. *Added in Databricks CLI version 1.9.0* |
| `url` | String | The URL of the Docker image. *Added in Databricks CLI version 1.9.0* |

#### Example

The following example defines an instance pool and a cluster that uses it:

```yaml
resources:
  instance_pools:
    my_pool:
      instance_pool_name: my-pool
      node_type_id: i3.xlarge
      min_idle_instances: 2
      max_capacity: 10
      idle_instance_autotermination_minutes: 15
      preloaded_spark_versions:
        - '15.4.x-scala2.12'

  clusters:
    my_cluster:
      cluster_name: my-cluster
      instance_pool_id: ${resources.instance_pools.my_pool.id}
      spark_version: '15.4.x-scala2.12'
      num_workers: 2
```
