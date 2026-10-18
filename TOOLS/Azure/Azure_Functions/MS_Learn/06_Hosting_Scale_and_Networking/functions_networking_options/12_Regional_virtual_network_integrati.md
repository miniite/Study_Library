---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_networking_options/12_Regional_virtual_network_integrati"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions networking options - Regional virtual network integration (outbound) - Routes

[← Regional virtual network integration (outbound) - Network security groups](<11_Regional_virtual_network_integrati.md>) · [Regional virtual network integration (outbound) - Outbound IP restrictions →](<13_Regional_virtual_network_integrati.md>) · section 12/20 of [Azure Functions networking options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/20)** - Explore all supported Azure Functions networking features, including IP restrictions, private and service endpoints, and virtual network integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use route tables to route outbound traffic from your app to wherever you want. By default, route tables only affect your RFC1918 destination traffic. When [Route All](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-vnet-integration#application-routing) is enabled, all of your outbound calls are affected. When you disable Route All, your route tables affect only private traffic (RFC1918). Routes that are set on your integration subnet won't affect replies to inbound app requests. Common destinations can include firewall devices or gateways.

If you want to route all outbound traffic on-premises, you can use a route table to send all outbound traffic to your ExpressRoute gateway. If you do route traffic to a gateway, be sure to set routes in the external network to send any replies back.

Border Gateway Protocol (BGP) routes also affect your app traffic. If you have BGP routes from something like an ExpressRoute gateway, your app outbound traffic is affected. By default, BGP routes affect only your RFC1918 destination traffic. When your function app is virtual network integrated with **Route All** enabled, all outbound traffic can be affected by your BGP routes.
