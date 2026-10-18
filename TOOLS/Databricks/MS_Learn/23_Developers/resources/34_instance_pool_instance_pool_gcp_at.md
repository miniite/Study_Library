---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/34_instance_pool_instance_pool_gcp_at"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - instance\_pool - instance\_pool.gcp\_attributes

[← instance\_pool - instance\_pool.disk\_spec](<33_instance_pool_instance_pool_disk_s.md>) · [instance\_pool - instance\_pool.node\_type\_flexibility →](<35_instance_pool_instance_pool_node_t.md>) · section 34/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 34/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Attributes related to instance pools running on Google Cloud Platform. If not specified at pool creation, a set of default values is used.

*Added in Databricks CLI version 1.9.0*

| Key | Type | Description |
| --- | --- | --- |
| `gcp_availability` | String | Determines whether the instance pool contains preemptible VMs, on-demand VMs, or preemptible VMs with a fallback to on-demand VMs if the former is unavailable. Valid values are `PREEMPTIBLE_GCP`, `ON_DEMAND_GCP`, and `PREEMPTIBLE_WITH_FALLBACK_GCP`. *Added in Databricks CLI version 1.9.0* |
| `local_ssd_count` | Integer | If provided, each node in the instance pool has this number of local SSDs attached. Each local SSD is 375 GB in size. For the supported number of local SSDs for each instance type, see the [GCP documentation](https://cloud.google.com/compute/docs/disks/local-ssd#choose_number_local_ssds). *Added in Databricks CLI version 1.9.0* |
| `zone_id` | String | Identifier for the availability zone/datacenter in which the pool resides, for example `us-west1-a`. The provided availability zone must be in the same region as the Databricks workspace. This is an optional field, and if not specified, a default zone is used. Set this field to `HA` for high availability, which spreads nodes across availability zones for the Databricks deployment region, or to one of the [available zones](https://cloud.google.com/compute/docs/regions-zones) for the machine type and region. If empty, Databricks picks an availability zone. *Added in Databricks CLI version 1.9.0* |
