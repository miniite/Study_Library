---
id: "TOOLS/Databricks/MS_Learn/18_Compute/configure/05_Performance_settings_Worker_node_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration reference - Performance settings - Worker node type

[← Performance settings - Use Photon acceleration](<04_Performance_settings_Use_Photon_ac.md>) · [Performance settings - Single-node compute →](<06_Performance_settings_Single_node_c.md>) · section 5/10 of [Compute configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Learn about the compute configuration settings available in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/configure](https://learn.microsoft.com/en-us/azure/databricks/compute/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A compute resource consists of one driver node and zero or more worker nodes. You can pick separate cloud provider instance types for the driver and worker nodes, although by default the driver node uses the same instance type as the worker node. The driver node setting is underneath the **Advanced performance** section.

Different families of instance types fit different use cases, such as memory-intensive or compute-intensive workloads. You can also select a pool to use as the worker or driver node.

Important

Do not use a pool with spot instances as your driver type. Select an on-demand driver type to prevent your driver from being reclaimed. See [Connect to pools](https://learn.microsoft.com/en-us/azure/databricks/compute/pool-).

In multi-node compute, worker nodes run the Spark executors and other services required for a properly functioning compute resource. When you distribute your workload with Spark, all of the distributed processing happens on worker nodes. Azure Databricks runs one executor per worker node. Therefore, the terms executor and worker are used interchangeably in the context of the Databricks architecture.

Tip

To run a Spark job, you need at least one worker node. If the compute resource has zero workers, you can run non-Spark commands on the driver node, but Spark commands will fail.

#### Flexible node types

If your workspace has flexible node types enabled, you can use flexible node types for your compute resource. Flexible node types allow your compute resource to fall back to alternative, compatible instance types when your specified instance type is unavailable. This behavior improves compute launch reliability by reducing capacity failures during compute launches. See [Improve compute launch reliability using flexible node types](<../flexible_node_types/_index.md>).

#### Worker node IP addresses

Azure Databricks launches worker nodes with two private IP addresses each. The node's primary private IP address hosts Azure Databricks internal traffic. The secondary private IP address is used by the Spark container for intra-cluster communication. This model allows Azure Databricks to provide isolation between multiple compute resources in the same workspace.

#### GPU instance types

For computationally challenging tasks that demand high performance, like those associated with deep learning, Azure Databricks supports compute resources that are accelerated with graphics processing units (GPUs). For more information, see [GPU-enabled compute](<../gpu/_index.md>).

#### Azure confidential computing VMs

Azure confidential computing VM types prevent unauthorized access to data while it's in use, including from the cloud operator. This VM type is beneficial to highly regulated industries and regions, as well as businesses with sensitive data in the cloud. For more information on Azure's confidential computing, see [Azure confidential computing](https://learn.microsoft.com/en-us/azure/confidential-computing/).

To run your workloads using Azure confidential computing VMs, select from the DC or EC series VM types in the worker and driver node dropdowns. See [Azure Confidential VM options](https://learn.microsoft.com/en-us/azure/confidential-computing/virtual-machine-solutions-amd).
