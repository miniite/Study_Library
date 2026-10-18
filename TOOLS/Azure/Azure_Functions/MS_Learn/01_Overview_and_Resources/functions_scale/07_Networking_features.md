---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_scale/07_Networking_features"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosting options - Networking features

[← Service limits](<06_Service_limits.md>) · [Certificates →](<08_Certificates.md>) · section 7/10 of [Azure Functions hosting options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Compare the various options you need to consider when choosing a hosting plan in which to run your function app in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Feature |[Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan)|[Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/consumption-plan)|[Premium plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-premium-plan)|[Dedicated plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dedicated-plan)/[ASE](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/environment/overview)|[Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/container-apps/functions-overview)<sup>1</sup> |  
|----------------|-----------|----------------|---------|---------------| ---| 
|[Inbound access restrictions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-networking-options#inbound-access-restrictions)|✅|✅|✅|✅|✅<sup>2</sup>| 
|[Private endpoints (inbound)](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-networking-options#private-endpoints)|✅|❌|✅|✅|❌|  
|[Service endpoints (inbound)](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-networking-options#service-endpoints)|✅|❌|✅|✅|✅|
|[Virtual network integration (outbound)](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-networking-options#virtual-network-integration)|✅|❌|✅|✅<sup>3</sup>|✅| 
|[Hybrid Connections](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-networking-options#hybrid-connections)|❌|❌|✅ (Windows only)|✅ (Windows only)|✅ (Windows only)|

1. For more information, see [Networking in Azure Container Apps environment](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/container-apps/networking). 
2. Managed through the Container Apps environment [ingress configuration](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/container-apps/ip-restrictions).
3. The Dedicated/ASE plan also supports [gateway-required virtual network integration](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/configure-gateway-required-vnet-integration).
