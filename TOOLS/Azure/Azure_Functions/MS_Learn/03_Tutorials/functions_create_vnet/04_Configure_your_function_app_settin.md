---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_create_vnet/04_Configure_your_function_app_settin"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Integrate Azure Functions with an Azure virtual network by using private endpoints - Configure your function app settings

[← Grant your function app access to Service Bus](<03_Grant_your_function_app_access_to.md>) · [Deploy a Service Bus trigger and HTTP trigger →](<05_Deploy_a_Service_Bus_trigger_and_H.md>) · section 4/5 of [Tutorial: Integrate Azure Functions with an Azure virtual network by using private endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - This tutorial shows you how to connect a function to an Azure virtual network and lock it down by using private endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In your function app, in the menu under **Settings**, select **Environment variables**.

1. To connect your function app to the Service Bus using managed identity, you need to add a Service Bus namespace setting. Select **+ Add** to create a new setting named **SERVICEBUS_CONNECTION__fullyQualifiedNamespace** with a value of **\<SERVICE_BUS_NAMESPACE\>.servicebus.windows.net**, replacing **\<SERVICE_BUS_NAMESPACE\>** with the name of your Service Bus namespace. When you finish, select **Apply**.

1. Since you're using an Elastic Premium hosting plan, In the **Environment variables** view, select the **App settings** tab. Verify that the **FUNCTIONS_WORKER_RUNTIME** setting has a value of **dotnet-isolated**. Then select the **Function runtime settings** tab. Set **Runtime Scale Monitoring** to **On**. Then select **Apply**. Runtime-driven scaling allows you to connect non-HTTP trigger functions to services that run inside your virtual network.

    ![Screenshot of how to enable runtime-driven scaling for Azure Functions.](<../../_media/11_enable_runtime_scaling_10b769.png>)

> **Note**
> Runtime scaling isn't needed for function apps hosted in a Dedicated App Service plan.
