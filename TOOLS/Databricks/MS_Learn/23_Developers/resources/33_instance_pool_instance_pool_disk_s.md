---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/33_instance_pool_instance_pool_disk_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - instance\_pool - instance\_pool.disk\_spec

[← instance\_pool - instance\_pool.azure\_attributes](<32_instance_pool_instance_pool_azure.md>) · [instance\_pool - instance\_pool.gcp\_attributes →](<34_instance_pool_instance_pool_gcp_at.md>) · section 33/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 33/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The specification of the disks to attach to all Spark containers.

*Added in Databricks CLI version 1.9.0*

| Key | Type | Description |
| --- | --- | --- |
| `disk_count` | Integer | The number of disks launched for each instance. This feature is only enabled for supported node types, and you can choose up to the limit of the disks supported by the node type. For node types with no OS disk, at least one disk must be specified, otherwise cluster creation fails. If disks are attached, Databricks configures Spark to use only the disks for scratch storage, because heterogenously sized scratch devices can lead to inefficient disk utilization. If no disks are attached, Databricks configures Spark to use instance store disks. If disks are specified, then the Spark configuration `spark.local.dir` is overridden. Disks are mounted at `/ebs0`, `/ebs1`, and so on for AWS, and at `/remote_volume0`, `/remote_volume1`, and so on for Azure. *Added in Databricks CLI version 1.9.0* |
| `disk_iops` | Integer | The number of IOPS to provision for each attached disk. *Added in Databricks CLI version 1.9.0* |
| `disk_size` | Integer | The size of each disk, in GiB, launched for each instance. Values must fall into the supported range for a particular instance type. For AWS, general purpose SSD is 100–4096 GiB and throughput optimized HDD is 500–4096 GiB. For Azure, Premium LRS (SSD) is 1–1023 GiB and Standard LRS (HDD) is 1–1023 GiB. *Added in Databricks CLI version 1.9.0* |
| `disk_throughput` | Integer | The disk throughput to provision for each attached disk, in MB per second. *Added in Databricks CLI version 1.9.0* |
| `disk_type` | Map | The type of disks to launch with the pool instances. Set either `azure_disk_volume_type` (valid values are `PREMIUM_LRS` and `STANDARD_LRS`) or `ebs_volume_type` (valid values are `GENERAL_PURPOSE_SSD` and `THROUGHPUT_OPTIMIZED_HDD`). *Added in Databricks CLI version 1.9.0* |
