---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_networking_options/05_Private_endpoints_inbound"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions networking options - Private endpoints (inbound)

[← Inbound access restrictions](<04_Inbound_access_restrictions.md>) · [Service endpoints (inbound) →](<06_Service_endpoints_inbound.md>) · section 5/20 of [Azure Functions networking options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/20)** - Explore all supported Azure Functions networking features, including IP restrictions, private and service endpoints, and virtual network integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Azure Private Endpoint](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/private-link/private-endpoint-overview) is a network interface that connects you privately and securely to a service powered by Azure Private Link. Private Endpoint uses a private IP address from your virtual network, effectively bringing the service into your virtual network.

You can use Private Endpoint for your functions hosted in the [Flex Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan), [Elastic Premium](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-premium-plan), and [Dedicated (App Service)](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dedicated-plan) plans.

If you want to make calls to Private Endpoints, then you must make sure that your DNS lookups resolve to the private endpoint. You can enforce this behavior in one of the following ways: 

* Integrate with Azure DNS private zones. When your virtual network doesn't have a custom DNS server, this is done automatically.
* Manage the private endpoint in the DNS server used by your app. To manage a private endpoint, you must know the endpoint address and use an A record to reference the endpoint you're trying to reach.
* Configure your own DNS server to forward to [Azure DNS private zones](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/dns/private-dns-privatednszone).

To learn more, see [using Private Endpoints for Web Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/overview-private-endpoint).

To call other services that have a private endpoint connection, such as storage or service bus, be sure to configure your app to make [outbound calls to private endpoints](#virtual-network-integration). For more details on using private endpoints with the storage account for your function app, visit [restrict your storage account to a virtual network](#restrict-your-storage-account-to-a-virtual-network).
