---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_networking_options/16_Hybrid_Connections"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions networking options - Hybrid Connections

[← Regional virtual network integration (outbound) - Automation](<15_Regional_virtual_network_integrati.md>) · [Connecting to Azure Services through a virtual network →](<17_Connecting_to_Azure_Services_throu.md>) · section 16/20 of [Azure Functions networking options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/20)** - Explore all supported Azure Functions networking features, including IP restrictions, private and service endpoints, and virtual network integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Hybrid Connections](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-relay/relay-hybrid-connections-protocol) is a feature of Azure Relay that you can use to access application resources in other networks. It provides access from your app to an application endpoint. You can't use it to access your application.

As used in Azure Functions, each hybrid connection correlates to a single TCP host and port combination. This means that the hybrid connection's endpoint can be on any operating system and any application as long as you're accessing a TCP listening port. The Hybrid Connections feature doesn't know or care what the application protocol is or what you're accessing. It just provides network access.

To learn more, see the [App Service documentation for Hybrid Connections](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-hybrid-connections). These same configuration steps support Azure Functions.

>**Important**
> Hybrid Connections is only supported when your function app runs on Windows. Linux apps aren't supported.
