---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_networking_options/04_Inbound_access_restrictions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions networking options - Inbound access restrictions

[← Quickstart resources](<03_Quickstart_resources.md>) · [Private endpoints (inbound) →](<05_Private_endpoints_inbound.md>) · section 4/20 of [Azure Functions networking options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/20)** - Explore all supported Azure Functions networking features, including IP restrictions, private and service endpoints, and virtual network integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

<a name="inbound-networking-features"></a>You can use access restrictions to define a priority-ordered list of IP addresses that are allowed or denied access to your app. The list can include IPv4 and IPv6 addresses, or specific virtual network subnets using [service endpoints](#use-service-endpoints). When there are one or more entries, an implicit "deny all" exists at the end of the list. IP restrictions work with all function-hosting options.

> **Note**
> With network restrictions in place, you can deploy only from within your virtual network, or when you put the IP address of the machine you're using to access the Azure portal on the **Safe Recipients** list. However, you can still manage the function using the portal.

To learn more, see [Azure App Service static access restrictions](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-ip-restrictions).

For the [legacy Container Apps integration](<../functions_container_apps_hosting/_index.md>), you manage inbound access through the Container Apps environment ingress configuration rather than App Service access restrictions. For more information, see [IP restrictions in Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/ip-restrictions). For the recommended hosting model, see [Networking and security for Azure Functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview#networking-and-security).
