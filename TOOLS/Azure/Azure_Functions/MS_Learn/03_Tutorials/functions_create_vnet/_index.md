---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_create_vnet"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Integrate Azure Functions with an Azure virtual network by using private endpoints

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet)

<!-- explainer:start -->
> **From Microsoft Learn** - This tutorial shows you how to connect a function to an Azure virtual network and lock it down by using private endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial shows you how to use Azure Functions to connect to resources in an Azure virtual network by using private endpoints. You create a new function app using a new storage account that's locked behind a virtual network by using the Azure portal. The virtual network uses a Service Bus queue trigger.

In this tutorial, you'll:

> [!div class="checklist"]
>
> - Create a function app in the Elastic Premium plan with virtual network integration and private endpoints.
> - Create Azure resources, such as the Service Bus
> - Lock down your Service Bus behind a private endpoint.
> - Deploy a function app that uses both the Service Bus and HTTP triggers.
> - Test to see that your function app is secure inside the virtual network.
> - Clean up resources.

## Sections (read in order)

1. [Create a function app in a Premium plan](<01_Create_a_function_app_in_a_Premium.md>)
2. [Lock down your Service Bus](<02_Lock_down_your_Service_Bus.md>)
3. [Grant your function app access to Service Bus](<03_Grant_your_function_app_access_to.md>)
4. [Configure your function app settings](<04_Configure_your_function_app_settin.md>)
5. [Deploy a Service Bus trigger and HTTP trigger](<05_Deploy_a_Service_Bus_trigger_and_H.md>)
