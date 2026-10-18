---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/32_instance_pool_instance_pool_azure"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - instance\_pool - instance\_pool.azure\_attributes

[← instance\_pool - instance\_pool.aws\_attributes](<31_instance_pool_instance_pool_aws_at.md>) · [instance\_pool - instance\_pool.disk\_spec →](<33_instance_pool_instance_pool_disk_s.md>) · section 32/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 32/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Attributes related to instance pools running on Azure. If not specified at pool creation, a set of default values is used.

*Added in Databricks CLI version 1.9.0*

| Key | Type | Description |
| --- | --- | --- |
| `availability` | String | The availability type used for the spot nodes. Valid values are `SPOT_AZURE` and `ON_DEMAND_AZURE`. *Added in Databricks CLI version 1.9.0* |
| `capacity_reservation_group` | String | The Azure capacity reservation group resource ID to use for launching VMs in this pool. When specified, VMs are launched using the provided capacity reservation. Omitting this field clears any existing configured capacity reservation group on the pool. Capacity reservations can only be specified when the workspace uses an injected VNet (a customer-defined VNet not managed by Databricks). The `databricks-login-prod` Enterprise Application must be granted the following four permissions:   - `Microsoft.Compute/capacityReservationGroups/read` - `Microsoft.Compute/capacityReservationGroups/deploy/action` - `Microsoft.Compute/capacityReservationGroups/capacityReservations/read` - `Microsoft.Compute/capacityReservationGroups/capacityReservations/deploy/action`   Use the format `/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Compute/capacityReservationGroups/{capacityReservationGroupName}`. *Added in Databricks CLI version 1.9.0* |
| `spot_bid_max_price` | Number | The maximum price for Azure spot instances, in US dollars (USD). For example, the value `2` sets a max price of $2.00 USD per hour. Set the max price to `-1` so that the VM isn't evicted based on price. The price for the VM is the current price for spot or the price for a standard VM, whichever is less, as long as there is capacity and quota available. *Added in Databricks CLI version 1.9.0* |
