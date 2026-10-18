---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_how_to_use_nat_gateway"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Control Azure Functions outbound IP with an Azure virtual network NAT gateway

**Learn page, split into 8 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway)

<!-- explainer:start -->
> **From Microsoft Learn** - A step-by-step tutorial that shows you how to configure NAT for a function connected to an Azure virtual network
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-nat-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Virtual network address translation (NAT) simplifies outbound-only internet connectivity for virtual networks. When configured on a subnet, all outbound connectivity uses your specified static public IP addresses. An NAT can be useful for apps that need to consume a third-party service that uses an allowlist of IP address as a security measure. To learn more, see [What is Azure NAT Gateway?](https://learn.microsoft.com/en-us/azure/azure-functions/../virtual-network/nat-gateway/nat-overview)

This tutorial shows you how to use NAT gateways to route outbound traffic from an HTTP triggered function. This function lets you check its own outbound IP address. During this tutorial, you'll:

> [!div class="checklist"]
> * Create a virtual network
> * Create a Premium plan function app
> * Create a public IP address
> * Create a NAT gateway
> * Configure function app to route outbound traffic through the NAT gateway

> **Note**
> You can't use a NAT gateway to route outbound traffic to an Azure Storage account in the same region as your function app. Services deployed in the same region your storage account use private Azure IP addresses for communication. For more information, see [NAT Gateway frequenty asked questions](https://learn.microsoft.com/en-us/azure/nat-gateway/faq#can-i-use-nat-gateway-to-connect-to-a-storage-account-public-endpoint-in-the-same-region).

## Sections (read in order)

1. [Topology](<01_Topology.md>)
2. [Create a virtual network](<02_Create_a_virtual_network.md>)
3. [Create a function app in a Premium plan](<03_Create_a_function_app_in_a_Premium.md>)
4. [Connect your function app to the virtual network](<04_Connect_your_function_app_to_the_v.md>)
5. [Create an HTTP trigger function](<05_Create_an_HTTP_trigger_function.md>)
6. [Create public IP](<06_Create_public_IP.md>)
7. [Create NAT gateway](<07_Create_NAT_gateway.md>)
8. [Clean up resources](<08_Clean_up_resources.md>)
