---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_networking_options/10_Regional_virtual_network_integrati"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions networking options - Regional virtual network integration (outbound) - Subnets

[← Regional virtual network integration (outbound) - Enable virtual network integration](<09_Regional_virtual_network_integrati.md>) · [Regional virtual network integration (outbound) - Network security groups →](<11_Regional_virtual_network_integrati.md>) · section 10/20 of [Azure Functions networking options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/20)** - Explore all supported Azure Functions networking features, including IP restrictions, private and service endpoints, and virtual network integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Virtual network integration depends on a dedicated subnet. When you provision a subnet, Azure reserves the first five IP addresses for internal use. The way remaining IP addresses are consumed depends on your hosting plan. Since subnet size can't be changed after assignment, use a subnet that's large enough to accommodate whatever scale your app might reach.

The following table summarizes the subnet requirements for each hosting plan:

| Hosting plan | VNet integration | Minimum subnet size | Recommended subnet size | Subnet delegation |
|---|---|---|---|---|
| Flex Consumption | Supported | /27 | /27 (single app), /26 (multiple apps) | `Microsoft.App/environments` |
| Elastic Premium (Windows) | Supported | /28 | /24 | `Microsoft.Web/serverFarms` |
| Elastic Premium (Linux) | Supported | /28 | /26 | `Microsoft.Web/serverFarms` |
| Dedicated (App Service) | Supported | /28 | /26 or larger | `Microsoft.Web/serverFarms` |
| Container Apps | Managed by environment | See [Container Apps networking](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/networking) | See [Container Apps networking](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/networking) | `Microsoft.App/environments` |
| Consumption | Not supported | N/A | N/A | N/A |

Make sure to select your hosting plan at the top of the article for plan-specific details.  

For the [legacy Container Apps integration](<../functions_container_apps_hosting/_index.md>), virtual network integration, subnet sizing, and subnet configuration are managed through the Container Apps environment. For more information, see [Networking in Azure Container Apps environment](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/networking). For the recommended hosting model, see [Networking and security for Azure Functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview#networking-and-security).

In Elastic Premium and Dedicated (App Service) plans, each running instance of your function app consumes one IP address from the subnet. When you scale up or down, the required address space may temporarily double to accommodate the transition. If multiple apps share the same subnet, the total IP address usage is the sum of all instances across those apps, plus the temporary doubling during scaling events.

#### IP Consumption Scenarios

| Scenario | IP Address Consumption |
|----------|-----------------------|
| One app, One instance | One IP address |
| One app, five instances | Five IP addresses |
| One app, scaling from five to ten instances | Up to 20 IP addresses (temporary, during scale operation) |
| Three apps, five instances each | 15 IP addresses |

#### CIDR Range Recommendations

| CIDR block size | Max available addresses | Max horizontal scale (instances)<sup>1</sup> |
|-----------------|-------------------------|---------------------------------|
| /28             | 11                      | 5                               |
| /27             | 27                      | 13                              |
| /26             | 59                      | 29                              |
| /25             | 123                     | 61<sup>2</sup>                  |
| /24             | 251                     | 125<sup>3</sup>                 |

1. Assumes that you need to scale up or down in either size or SKU at some point.
2. Although the number of IP addresses supports 61 instances, individual apps on the Dedicated plan have a [30 instance maximum](<../../01_Overview_and_Resources/functions_scale/04_Scale.md#scale>).
3. Although the number of IP addresses supports 125 instances, individual apps on the Elastic Premium plan have a [100 instance maximum](<../../01_Overview_and_Resources/functions_scale/04_Scale.md#scale>).

#### Additional Considerations

* To avoid any issues with subnet capacity for Functions Elastic Premium plans, you should use a /24 with 256 addresses for Windows and a /26 with 64 addresses for Linux. When creating subnets in Azure portal as part of integrating with the virtual network, a minimum size of /24 and /26 is required for Windows and Linux respectively.
* Each App Service plan can support up to two subnets that can be used for VNet integration. Multiple apps from a single App Service plan can join the same subnet, but apps from a different plan can't use that same subnet.

In the Flex Consumption plan, outbound network traffic from function app instances is routed through shared gateways that are dedicated to the subnet. At most 27 shared gateways (27 IP addresses) are used per subnet, regardless of how many apps are integrated. When a subnet is used for too many instances or for apps performing I/O-intensive workloads, network capacity issues such as increased latency and timeouts might occur. The scale-out of apps won't be affected.

> **Important**
> Integrating Flex Consumption function apps with a subnet size less than /27 or integrating multiple apps with a /27 size subnet reduces the available outbound network capacity for them. If you plan to do so, load test your apps with production-scale workloads to ensure network capacity constraints aren't observed.

#### CIDR Range Recommendations

| CIDR block size | Usable addresses | Max instances | Recommendation |
|-----------------|------------------|---------------|----------------|
| /27             | 27               | 1,000         | Recommended for a single function app |
| /26             | 59               | 1,000+        | Recommended for multiple apps, or when scaling beyond 1,000 instances<sup>*</sup> |

<sup>*</sup> Contact the product group to request an increase to your maximum instance count.
