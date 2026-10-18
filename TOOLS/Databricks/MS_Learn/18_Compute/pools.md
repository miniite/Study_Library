---
id: "TOOLS/Databricks/MS_Learn/18_Compute/pools"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/pools"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pool configuration reference

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/pools)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create an Azure Databricks pool in the UI, including the available configuration options for new pools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/pools](https://learn.microsoft.com/en-us/azure/databricks/compute/pools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes the available settings when creating a pool using the UI. To learn how to use the Databricks CLI to create a pool, see [Databricks CLI commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands). To learn how to use the REST API to create a pool, see the [Instance Pools API](https://docs.databricks.com/api/workspace/instancepools).

Note

If your workload supports serverless compute, Databricks recommends using serverless compute instead of pools to take advantage of always-on, scalable compute. See [Connect to serverless compute](<serverless.md>).

## Pool size

When you create a pool, in order to control its size, you can set three parameters: minimum idle instances, maximum capacity, and idle instance auto termination.

### Minimum Idle Instances

The minimum number of instances the pool keeps idle. These instances do not terminate, regardless of the auto termination settings. If a cluster consumes idle instances from the pool, Azure Databricks provisions additional instances to maintain the minimum.

### Maximum Capacity

The maximum number of instances the pool can provision. If set, this value constrains *all instances* (idle + used). If a cluster using the pool requests more instances than this number during [autoscaling](<configure/_index.md>), the request fails with an `INSTANCE_POOL_MAX_CAPACITY_FAILURE` error.

This configuration is *optional*. Azure Databricks recommend setting a value only in the following circumstances:

- You have an instance quota you *must* stay under.
- You want to protect one set of work from impacting another set of work. For example, suppose your instance quota is 100 and you have teams A and B that need to run jobs. You can create pool A with a max 50 and pool B with max 50 so that the two teams share the 100 quota fairly.
- You need to cap cost.

### Idle instance auto termination

The time in minutes above the value set in [Minimum Idle Instances](#pool-min) that instances can be idle before being terminated by the pool.

## Instance types

A pool consists of both idle instances kept ready for new clusters and instances in use by running clusters. All of these instances are of the same instance provider type, selected when creating a pool.

A pool's instance type cannot be edited. Clusters attached to a pool use the same instance type for the driver and worker nodes. Different families of instance types fit different use cases, such as memory-intensive or compute-intensive workloads.

Azure Databricks always provides one year's deprecation notice before ceasing support for an instance type.

Note

If your security requirements include [compute isolation](https://learn.microsoft.com/en-us/azure/azure-government/azure-secure-isolation-guidance#compute-isolation), select a [Standard\_F72s\_V2](https://learn.microsoft.com/en-us/azure/virtual-machines/fsv2-series) instance as your worker type. These instance types represent isolated virtual machines that consume the entire physical host and provide the necessary level of isolation required to support, for example, US Department of Defense Impact Level 5 (IL5) workloads.

## Preloaded Databricks Runtime version

You can speed up cluster launches by selecting a Databricks Runtime version to be loaded on idle instances in the pool. If a user selects that runtime when they create a cluster backed by the pool, that cluster will launch even more quickly than a pool-backed cluster that doesn't use a preloaded Databricks Runtime version.

Setting this option to **None** slows down cluster launches, as it causes the Databricks Runtime version to download on demand to idle instances in the pool. When the cluster releases the instances in the pool, the Databricks Runtime version remains cached on those instances. The next cluster creation operation that uses the same Databricks Runtime version might benefit from this caching behavior, but it is not guaranteed.

## Preloaded Docker image

Docker images are supported with pools if you use the [Instance Pools API](https://docs.databricks.com/api/workspace/instancepools) to create the pool. See [Use Databricks Container Services with an instance pool](<custom_containers_standard/_index.md>) for more information.

## Pool tags

Pool tags allow you to easily monitor the cost of cloud resources used by various groups in your organization. You can specify tags as key-value pairs when you create a pool, and Azure Databricks applies these tags to cloud resources like VMs and disk volumes, as well as [DBU usage reports](<../25_Administration/usage_detail_tags.md>).

For convenience, Azure Databricks applies three default tags to each pool: `Vendor`,
`DatabricksInstancePoolId`, and `DatabricksInstancePoolCreatorId`. You can also add custom tags when you create a pool. You can add up to 41 custom tags.

### Custom tags

To add additional tags to the pool, navigate to the **Tabs** tab at the bottom of the **Create Pool** page. Click the **+ Add** button, then enter the key-value pair.

Pool-backed clusters inherit default and custom tags from the pool configuration. For detailed information about how pool tags and cluster tags work together, see [Use tags to attribute and track usage](<../25_Administration/usage_detail_tags.md>).

## Autoscaling local storage

It can often be difficult to estimate how much disk space a particular job will take. To save you
from having to estimate how many gigabytes of managed disk to attach to your pool at creation
time, Azure Databricks automatically enables autoscaling local storage on all Azure Databricks pools.

With autoscaling local storage, Azure Databricks monitors the amount of free disk space available on your
pool's instances. If an instance runs too low on disk, a new managed disk is attached automatically
before it runs out of disk space. Disks are attached up to a limit of 5 TB of total disk space per
virtual machine (including the virtual machine's initial local storage).

The managed disks attached to a virtual machine are detached only when the virtual machine is
returned to Azure. That is, managed disks are never detached from a virtual machine as long as it is
part of a pool.

## Spot instances

To save cost, you can choose to use [spot instances](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms) by checking the **All Spot** radio button.

Clusters in the pool will launch with spot instances for all nodes, driver and worker (as opposed to the hybrid on-demand driver and spot instance workers for non-pool clusters).

If spot instances are evicted due to unavailability, on-demand instances do not replace evicted instances.

## Azure capacity reservation group

You can launch a pool's instances against an [Azure capacity reservation group](<configure/10_Advanced_settings.md#azure-capacity-reservation-group>) by setting the `capacity_reservation_group` field in the pool's `azure_attributes` to the group's resource ID. Configure it through the Instance Pools API or the Azure Databricks SDKs. The same requirements apply as for clusters: on-demand instances only, and only workspaces that use [VNet injection](<../26_Security_compliance/vnet_inject/_index.md>).

If you omit this field when you edit a pool, Azure Databricks clears any capacity reservation group already configured on the pool.
