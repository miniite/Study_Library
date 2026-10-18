---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/13_cluster_cluster_aws_attributes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - cluster - cluster.aws\_attributes

[← cluster - cluster.autoscale](<12_cluster_cluster_autoscale.md>) · [cluster - cluster.azure\_attributes →](<14_cluster_cluster_azure_attributes.md>) · section 13/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Attributes related to clusters running on Amazon Web Services.

| Key | Type | Description |
| --- | --- | --- |
| `zone_id` | String | Identifier for the availability zone/datacenter in which the cluster resides. This string will be of a form like `us-west-2a`. |
| `availability` | String | Availability type used for all subsequent nodes past the `first_on_demand` ones. Valid values are `SPOT`, `ON_DEMAND`, `SPOT_WITH_FALLBACK`. If `first_on_demand` is zero, this availability type is used for the entire cluster. |
| `spot_bid_price_percent` | Integer | The max price for AWS spot instances, as a percentage of the corresponding instance type's on-demand price. |
| `instance_profile_arn` | String | Nodes for this cluster will only be placed on AWS instances with this instance profile. |
| `first_on_demand` | Integer | The first `first_on_demand` nodes of the cluster will be placed on on-demand instances. This value should be greater than `0`, to make sure the cluster driver node is placed on an on-demand instance. |
| `ebs_volume_type` | String | The type of EBS volumes that will be launched with this cluster. Valid values are `GENERAL_PURPOSE_SSD` or `THROUGHPUT_OPTIMIZED_HDD`. |
| `ebs_volume_count` | Integer | The number of volumes launched for each instance. |
| `ebs_volume_size` | Integer | The size of each EBS volume (in GiB) launched for each instance. |
| `ebs_volume_iops` | Integer | The number of IOPS per EBS gp3 volume. |
| `ebs_volume_throughput` | Integer | The throughput per EBS gp3 volume, in MiB per second. |
