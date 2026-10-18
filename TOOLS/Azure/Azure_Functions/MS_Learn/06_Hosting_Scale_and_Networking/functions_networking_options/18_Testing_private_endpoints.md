---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_networking_options/18_Testing_private_endpoints"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions networking options - Testing private endpoints

[← Connecting to Azure Services through a virtual network](<17_Connecting_to_Azure_Services_throu.md>) · [Troubleshooting →](<19_Troubleshooting.md>) · section 18/20 of [Azure Functions networking options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/20)** - Explore all supported Azure Functions networking features, including IP restrictions, private and service endpoints, and virtual network integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When testing functions in a function app with private endpoints, you must do your testing from within the same virtual network, such as on a virtual machine (VM) in that network. To use the **Code + Test** option in the portal from that VM, you need to add following [CORS origins](<../functions_how_to_use_azure_function_app_setti/_index.md>) to your function app:

* `https://functions-next.azure.com`
* `https://functions-staging.azure.com`
* `https://functions.azure.com`
* `https://portal.azure.com`

When you restrict access to your function app with private endpoints or any other access restriction, you also must add the service tag `AzureCloud` to the allowed list. To update the allowed list:

1. Navigate to your function app and select **Settings** > **Networking**. Under **Inbound traffic configuration** > **Public network access**, select **Enabled with no access restrictions**.

1. Make sure that **Public network access** is set to **Enabled from select virtual networks and IP addresses**.

1. **Add a rule** under Site access and rules:

    1. Select `Service Tag` as the Source settings **Type** and `AzureCloud` as the **Service Tag**.

    1. Make sure the action is **Allow**, and set your desired name and priority.
