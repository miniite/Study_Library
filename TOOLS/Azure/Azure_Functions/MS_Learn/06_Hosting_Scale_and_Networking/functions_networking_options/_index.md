---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_networking_options"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions networking options

**Learn page, split into 20 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options)

<!-- explainer:start -->
> **From Microsoft Learn** - Explore all supported Azure Functions networking features, including IP restrictions, private and service endpoints, and virtual network integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use this article to choose networking features for your Azure Functions hosting option. Start by identifying the direction of the connection:

- **Inbound networking** controls how clients connect to your function app.
- **Outbound networking** controls how your app connects to private endpoints and other network-restricted dependencies.

A solution can require both. For example, a function app might receive requests through a private endpoint while using virtual network integration to reach a network-restricted storage account.

## Sections (read in order)

1. [Compare hosting options](<01_Compare_hosting_options.md>)
2. [Choose a networking path](<02_Choose_a_networking_path.md>)
3. [Quickstart resources](<03_Quickstart_resources.md>)
4. [Inbound access restrictions](<04_Inbound_access_restrictions.md>)
5. [Private endpoints (inbound)](<05_Private_endpoints_inbound.md>)
6. [Service endpoints (inbound)](<06_Service_endpoints_inbound.md>)
7. [Virtual network integration (outbound)](<07_Virtual_network_integration_outbou.md>)
8. [Regional virtual network integration (outbound)](<08_Regional_virtual_network_integrati.md>)
9. [Regional virtual network integration (outbound) - Enable virtual network integration](<09_Regional_virtual_network_integrati.md>)
10. [Regional virtual network integration (outbound) - Subnets](<10_Regional_virtual_network_integrati.md>)
11. [Regional virtual network integration (outbound) - Network security groups](<11_Regional_virtual_network_integrati.md>)
12. [Regional virtual network integration (outbound) - Routes](<12_Regional_virtual_network_integrati.md>)
13. [Regional virtual network integration (outbound) - Outbound IP restrictions](<13_Regional_virtual_network_integrati.md>)
14. [Regional virtual network integration (outbound) - Azure DNS private zones](<14_Regional_virtual_network_integrati.md>)
15. [Regional virtual network integration (outbound) - Automation](<15_Regional_virtual_network_integrati.md>)
16. [Hybrid Connections](<16_Hybrid_Connections.md>)
17. [Connecting to Azure Services through a virtual network](<17_Connecting_to_Azure_Services_throu.md>)
18. [Testing private endpoints](<18_Testing_private_endpoints.md>)
19. [Troubleshooting](<19_Troubleshooting.md>)
20. [Related articles](<20_Related_articles.md>)
