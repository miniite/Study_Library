---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/07_Configure_virtual_network_integrat"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - Configure virtual network integration - Subnet sizing and requirements

[← Configure virtual network integration - How Flex Consumption networking works](<06_Configure_virtual_network_integrat.md>) · [Configure virtual network integration - Enable virtual network integration when you create the app →](<08_Configure_virtual_network_integrat.md>) · section 7/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Choose an appropriately sized subnet for your Flex Consumption apps. The following table provides guidance based on your scenario:

| Scenario | Recommended CIDR | Usable IPs | Notes |
| ------ | ------ | ------- | ------- |
| Single Flex app | `/27` | 27 | Minimum supported subnet size for one app |
| Multiple Flex apps in one subnet | `/26` | 59 | Recommended when hosting multiple apps and for high-scale workloads (1,000+ instances); provides adequate gateway capacity |

#### Subnet delegation

- Delegate the subnet to `Microsoft.App/environments`. This delegation differs from Premium and Dedicated plans, which use `Microsoft.Web/serverFarms`.
- [Register](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/resource-providers-and-types#register-resource-provider) the `Microsoft.App` resource provider in your subscription.

#### Subnet usage restrictions

- The subnet can't already be used for private endpoints or service endpoints, and it can't be delegated to other hosting plans or services.
- You can't share the same subnet between an Azure Container Apps environment and a Flex Consumption app.

#### Subnet sharing

- You can share the same subnet with more than one app running in a Flex Consumption plan. However, because networking resources are shared across all apps, one function app can affect the performance of others on the same subnet. Consider the aggregate demand when packing multiple apps into a small subnet.
- The subnet and app must be in the same region.

#### IP allocation and planning

- Flex Consumption apps don't assign a unique IP address to each instance. Instead, a pool of network gateways uses IP addresses from the subnet. The guideline of reserving 40 IPs per app helps ensure there are sufficient IP addresses for the gateway pool and other infrastructure components, but actual usage is typically lower.
- A `/27` subnet (27 usable IPs) is sufficient for a single app supporting up to 1,000 instances due to IP multiplexing. For multiple apps or high-scale workloads, use a `/26` subnet to provide adequate gateway capacity.
- When many apps share a subnet and many scale out with significant outbound traffic, outbound network throughput can become a bottleneck rather than IP addresses being exhausted. Evaluate performance at your planned production scale.
