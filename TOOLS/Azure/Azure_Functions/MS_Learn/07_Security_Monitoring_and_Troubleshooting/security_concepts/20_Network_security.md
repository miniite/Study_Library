---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/security_concepts/20_Network_security"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Securing Azure Functions - Network security

[← Secure deployment](<19_Secure_deployment.md>) · [overview ↑](<_index.md>) · section 20/20 of [Securing Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/20)** - Learn how to secure your Azure Functions code against common attacks by using best practices and built-in security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts](https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By restricting network access to your function app, you can control who can access your functions endpoints. Functions uses App Service infrastructure to enable your functions to access resources without using internet-routable addresses or to restrict internet access to a function endpoint. To learn more about these networking options, see [Azure Functions networking options](<../../06_Hosting_Scale_and_Networking/functions_networking_options/_index.md>).

### Set access restrictions

Access restrictions allow you to define lists of allow and deny rules to control traffic to your app. Rules are evaluated in priority order. If you don't define any rules, your app accepts traffic from any address. For more information, see [Azure App Service access restrictions](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-ip-restrictions).

### Secure the storage account

When you create a function app, you must create or link to a general-purpose Azure Storage account that supports Blob, Queue, and Table storage. You can replace this storage account with one that is secured by a virtual network with access enabled by service endpoints or private endpoints. For more information, see [Restrict your storage account to a virtual network](<../../06_Hosting_Scale_and_Networking/functions_networking_options/17_Connecting_to_Azure_Services_throu.md#restrict-your-storage-account-to-a-virtual-network>).

### Deploy your function app to a virtual network

[Azure Private Endpoint](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/private-link/private-endpoint-overview) is a network interface that connects you privately and securely to a service powered by Azure Private Link. Private Endpoint uses a private IP address from your virtual network, effectively bringing the service into your virtual network.

You can use Private Endpoint for your functions hosted in the [Flex Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan), [Elastic Premium](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-premium-plan), and [Dedicated (App Service)](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dedicated-plan) plans.

If you want to make calls to Private Endpoints, then you must make sure that your DNS lookups resolve to the private endpoint. You can enforce this behavior in one of the following ways: 

* Integrate with Azure DNS private zones. When your virtual network doesn't have a custom DNS server, this is done automatically.
* Manage the private endpoint in the DNS server used by your app. To manage a private endpoint, you must know the endpoint address and use an A record to reference the endpoint you're trying to reach.
* Configure your own DNS server to forward to [Azure DNS private zones](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/dns/private-dns-privatednszone).

To learn more, see [using Private Endpoints for Web Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/app-service/overview-private-endpoint).

### Deploy your function app in isolation

Azure App Service Environment provides a dedicated hosting environment in which to run your functions. These environments let you configure a single front-end gateway that you can use to authenticate all incoming requests. For more information, see [Integrate your ILB App Service Environment with the Azure Application Gateway](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/environment/integrate-with-application-gateway).

### Use a gateway service

By using gateway services such as [Azure Application Gateway](https://learn.microsoft.com/en-us/azure/azure-functions/../application-gateway/overview) and [Azure Front Door](https://learn.microsoft.com/en-us/azure/azure-functions/../frontdoor/front-door-overview), you can set up a Web Application Firewall (WAF). WAF rules monitor or block detected attacks, which provides an extra layer of protection for your functions. To set up a WAF, your function app needs to run in an ASE or use Private Endpoints (preview). For more information, see [Using private endpoints](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/networking/private-endpoint).

## Next steps

+ [Azure security baseline for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/security-baseline)
+ [Azure Functions diagnostics](<../functions_diagnostics.md>)
