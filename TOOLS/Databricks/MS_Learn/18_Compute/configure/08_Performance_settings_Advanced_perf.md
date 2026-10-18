---
id: "TOOLS/Databricks/MS_Learn/18_Compute/configure/08_Performance_settings_Advanced_perf"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration reference - Performance settings - Advanced performance settings

[← Performance settings - Enable autoscaling](<07_Performance_settings_Enable_autosc.md>) · [Tags →](<09_Tags.md>) · section 8/10 of [Compute configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Learn about the compute configuration settings available in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/configure](https://learn.microsoft.com/en-us/azure/databricks/compute/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following setting appear under the **Advanced performance** section in the simple form compute UI.

- [Spot instances](#-spot-instances)
- [Automatic termination](#automatic-termination)
- [Driver type](#driver-type)

#### Spot instances

To save cost, you can choose to use [spot instances, also known as Azure Spot VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms) by checking the **Spot instances** checkbox.

![Configure spot](<../../_media/spot_azure_85793e_6cbaff.png>)

The first instance will always be on-demand (the driver node is always on-demand) and subsequent instances will be spot instances.

If instances are evicted due to unavailability, Azure Databricks will attempt to acquire new spot instances to replace the evicted instances. If spot instances can't be acquired, on-demand instances are deployed to replace the evicted instances. This on-demand failback is only supported for spot instances that have been fully acquired and are running. Spot instances that fail during setup are not automatically replaced.

Additionally, when new nodes are added to existing compute resources, Azure Databricks attempts to acquire spot instances for those nodes.

#### Automatic termination

You can set auto termination for compute in the **Performance** section of the create compute form. During compute creation, specify an inactivity period in minutes after which you want the compute resource to terminate.

If the difference between the current time and the last command run on the compute resource is more than the inactivity period specified, Azure Databricks automatically terminates that compute resource. For more information on compute termination, see [Terminate a compute](<../clusters_manage/_index.md>).

#### Driver type

You can select the driver type under the **Advanced performance** section. The driver node maintains state information of all notebooks attached to the compute resource. The driver node also maintains the SparkContext, interprets all the commands you run from a notebook or a library on the compute resource, and runs the Apache Spark master that coordinates with the Spark executors.

The default value of the driver node type is the same as the worker node type. You can choose a larger driver node type with more memory if you are planning to `collect()` a lot of data from Spark workers and analyze them in the notebook.

Tip

Since the driver node maintains all of the state information of the notebooks attached, make sure to detach unused notebooks from the driver node.
