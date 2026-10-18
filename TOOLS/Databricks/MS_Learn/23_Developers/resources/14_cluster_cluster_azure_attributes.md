---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/14_cluster_cluster_azure_attributes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - cluster - cluster.azure\_attributes

[← cluster - cluster.aws\_attributes](<13_cluster_cluster_aws_attributes.md>) · [cluster - cluster.azure\_attributes.log\_analytics\_info →](<15_cluster_cluster_azure_attributes_l.md>) · section 14/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Attributes related to clusters running on Microsoft Azure.

| Key | Type | Description |
| --- | --- | --- |
| `first_on_demand` | Integer | The first `first_on_demand` nodes of the cluster will be placed on on-demand instances. |
| `availability` | String | Availability type used for all subsequent nodes past the `first_on_demand` ones. Valid values are `SPOT_AZURE`, `ON_DEMAND_AZURE`, `SPOT_WITH_FALLBACK_AZURE`. If `first_on_demand` is zero, this availability type is used for the entire cluster. |
| `spot_bid_max_price` | Number | The max price for Azure spot instances. Use `-1` to specify lowest price. |
| `capacity_reservation_group` | String | The Azure capacity reservation group resource ID to use for launching VMs, in the format `/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Compute/capacityReservationGroups/{capacityReservationGroupName}`. When specified, VMs are launched using the provided capacity reservation. Capacity reservations can only be specified when the workspace uses an injected VNet (a customer-defined VNet not managed by Databricks). The `databricks-login-prod` Enterprise Application must be granted the following four permissions: `Microsoft.Compute/capacityReservationGroups/read`, `Microsoft.Compute/capacityReservationGroups/deploy/action`, `Microsoft.Compute/capacityReservationGroups/capacityReservations/read`, and `Microsoft.Compute/capacityReservationGroups/capacityReservations/deploy/action`. *Added in Databricks CLI version 1.5.0* |
| `log_analytics_info` | Map | The configuration for Azure Log Analytics agent. See [log\_analytics\_info](#cluster-azure_attributes-log_analytics_info). |
