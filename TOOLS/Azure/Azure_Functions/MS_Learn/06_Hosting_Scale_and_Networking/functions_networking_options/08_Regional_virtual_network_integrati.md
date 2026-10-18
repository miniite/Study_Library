---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_networking_options/08_Regional_virtual_network_integrati"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions networking options - Regional virtual network integration (outbound)

[← Virtual network integration (outbound)](<07_Virtual_network_integration_outbou.md>) · [Regional virtual network integration (outbound) - Enable virtual network integration →](<09_Regional_virtual_network_integrati.md>) · section 8/20 of [Azure Functions networking options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/20)** - Explore all supported Azure Functions networking features, including IP restrictions, private and service endpoints, and virtual network integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Using regional virtual network integration enables your app to access:

* Resources in the same virtual network as your app.
* Resources in virtual networks peered to the virtual network your app is integrated with.
* Service endpoint secured services.
* Resources across Azure ExpressRoute connections.
* Resources across peered connections, which include Azure ExpressRoute connections.
* Private endpoints.

When you use regional virtual network integration, you can use the following Azure networking features:

* **[Network security groups (NSGs)](#network-security-groups)**: You can block outbound traffic with an NSG that's placed on your integration subnet. The inbound rules don't apply because you can't use virtual network integration to provide inbound access to your app.
* **[Route tables (UDRs)](#routes)**: You can place a route table on the integration subnet to send outbound traffic where you want.

> **Note**
> When you route all of your outbound traffic into your virtual network, it's subject to the NSGs and UDRs that are applied to your integration subnet. When virtual network is integrated, your function app's outbound traffic to public IP addresses is still sent from the addresses that are listed in your app properties, unless you provide routes that direct the traffic elsewhere.
>
> Regional virtual network integration isn't able to use port 25.

Considerations:

* The app and the virtual network must be in the same region.
* Ensure that the `Microsoft.App` Azure resource provider is enabled for your subscription by [following these instructions](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/resource-providers-and-types#register-resource-provider). This is needed for subnet delegation. The Azure portal and Azure CLI enforce this registration when you create a Flex Consumption app, since virtual network integration can be enabled at any point after your app is created.
* The subnet delegation required when running in a Flex Consumption plan is `Microsoft.App/environments`. This differs from the Elastic Premium and Dedicated (App Service) plans, which have a different delegation requirement.
* Refer to the [Subnets](#subnets) section for Flex Consumption specific sizing considerations.
* The subnet can't already be in use for other purposes (like private or service endpoints, or [delegated](https://learn.microsoft.com/en-us/azure/azure-functions/../virtual-network/subnet-delegation-overview) to any other hosting plan or service). While you can share the same subnet with multiple Flex Consumption apps, the networking resources are shared across these function apps, which can lead to one app impacting the performance of others on the same subnet.
* You can't share the same subnet between a Container Apps environment and a Flex Consumption app.

Considerations:

* The feature is available for Elastic Premium and App Service Premium V2 and Premium V3. It's also available in Standard but only from newer App Service deployments. If you're on an older deployment, you can only use the feature from a Premium V2 App Service plan. If you want to make sure you can use the feature in a Standard App Service plan, create your app in a Premium V3 App Service plan. Those plans are only supported on our newest deployments. You can scale down if you desire after that.
* Isolated plan apps that are in an App Service Environment can't use the feature.
* The app and the virtual network must be in the same region.
* The feature requires a subnet that's a /28 or larger in an Azure Resource Manager virtual network.
* Multiple App Service plans can use the integration subnet.
* You can have up to two regional virtual network integrations per App Service plan. Multiple apps in the same App Service plan can use the same integration subnet.
* The subnet you choose can't already be used for other purposes, such as with private endpoints or service endpoints, or be delegated to any other hosting plan or service.
* You can share the same subnet with more than one app in an App Service plan. Because the networking resources are shared across all apps, one function app might affect the performance of others on the same subnet.
* You can't delete a virtual network with an integrated app. Remove the integration before you delete the virtual network.
* You can't change the subscription of an app or a plan while there's an app that's using regional virtual network integration.
