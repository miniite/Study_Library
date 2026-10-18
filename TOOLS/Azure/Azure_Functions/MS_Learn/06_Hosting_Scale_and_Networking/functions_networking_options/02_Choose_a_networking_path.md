---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_networking_options/02_Choose_a_networking_path"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions networking options - Choose a networking path

[← Compare hosting options](<01_Compare_hosting_options.md>) · [Quickstart resources →](<03_Quickstart_resources.md>) · section 2/20 of [Azure Functions networking options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/20)** - Explore all supported Azure Functions networking features, including IP restrictions, private and service endpoints, and virtual network integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For inbound traffic, choose the control that matches how clients must reach the app:

- To keep the public endpoint and allow or deny selected sources, use [inbound access restrictions](#inbound-access-restrictions).
- To expose the app through a private IP address in your virtual network, use a [private endpoint](#private-endpoints). Private endpoints aren't supported on the Consumption plan or for the function app in the legacy Container Apps integration.
- For the recommended Azure Functions on Azure Container Apps hosting model, use the [Azure Container Apps networking documentation](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/networking).

For outbound traffic, choose the scenario that matches what your app needs to access. The Functions virtual network paths in the following table apply to Flex Consumption, Elastic Premium, and Dedicated (App Service). The Consumption plan doesn't support outbound virtual network integration. For both Container Apps hosting models, the Container Apps environment manages outbound connectivity.

| Scenario | Start here |
| --- | --- |
| Private endpoint, private IP address, or service restricted to selected subnets | [Virtual network integration](#virtual-network-integration) |
| Host, content, or deployment storage restricted to a virtual network | [Restrict your storage account to a virtual network](<../configure_networking_how_to/01_Restrict_your_storage_account_to_a.md#restrict-your-storage-account-to-a-virtual-network>) |
| Queue, topic, event stream, or other trigger source restricted to a virtual network | [Virtual network triggers](#virtual-network-triggers-non-http) |
| Predictable public source IP address for an allow list | [Function app IP addresses](<../ip_addresses/04_Dedicated_IP_addresses.md#virtual-network-nat-gateway-for-outbound-static-ip>) |
| Container image in a network-restricted registry for a custom container on a Functions plan | [Route container image pull traffic](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-vnet-integration-routing#container-image-pull) |
| Deployment to an app or storage account with public access disabled | [Secured virtual networks](<../../08_Deployment_and_Integration/functions_deployment_technologies/03_Key_concepts.md#secured-virtual-networks>) |
| Outbound access from a function hosted on Container Apps | [Networking in Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/networking) |
| DNS failure, dependency timeout, or connection that works locally but not in Azure | [Troubleshooting](#troubleshooting) |

Virtual network integration affects outbound traffic from the app. It doesn't provide private inbound access to the app.
