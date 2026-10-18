---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/16_cluster_cluster_gcp_attributes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - cluster - cluster.gcp\_attributes

[← cluster - cluster.azure\_attributes.log\_analytics\_info](<15_cluster_cluster_azure_attributes_l.md>) · [cluster - cluster.cluster\_log\_conf →](<17_cluster_cluster_cluster_log_conf.md>) · section 16/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Attributes related to clusters running on Google Cloud Platform.

| Key | Type | Description |
| --- | --- | --- |
| `use_preemptible_executors` | Boolean | Whether to use preemptible executors. Preemptible executors are preemptible GCE instances that may be reclaimed by GCE at any time. |
| `google_service_account` | String | The Google service account to be used by the Databricks cluster VM instances. |
| `local_ssd_count` | Integer | The number of local SSDs to attach to each node in the cluster. The default value is `0`. |
| `zone_id` | String | Identifier for the availability zone/datacenter in which the cluster resides. |
| `availability` | String | Determines whether the Spark executors are scheduled to run on preemptible VMs, on-demand VMs, or preemptible VMs with a fallback to on-demand VMs if the former is unavailable. Valid values are `PREEMPTIBLE_GCP`, `ON_DEMAND_GCP`, `PREEMPTIBLE_WITH_FALLBACK_GCP`. |
| `boot_disk_size` | Integer | The size of the boot disk in GB. Values typically range from 100 to 1000. |
