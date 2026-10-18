---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_create_vnet/03_Grant_your_function_app_access_to"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Integrate Azure Functions with an Azure virtual network by using private endpoints - Grant your function app access to Service Bus

[← Lock down your Service Bus](<02_Lock_down_your_Service_Bus.md>) · [Configure your function app settings →](<04_Configure_your_function_app_settin.md>) · section 3/5 of [Tutorial: Integrate Azure Functions with an Azure virtual network by using private endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - This tutorial shows you how to connect a function to an Azure virtual network and lock it down by using private endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-vnet); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Since you enabled a system-assigned managed identity during app creation, you can now use role-based access control (RBAC) to grant the function app access to your Service Bus.

1. In your Service Bus namespace, select **Access control (IAM)**.

1. Select **Add** > **Add role assignment**.

1. Search for **Azure Service Bus Data Receiver**, select the role, and then select **Next**.

1. On the **Members** tab, for **Assign access to**, select **Managed identity**.

1. Select **+ Select members**, find and select the managed identity for your function app, and then select **Select**.

1. Select **Review + assign** to complete the role assignment.

For more information about identity-based connections, see [Identity-based connections](<../../05_Triggers_and_Bindings/functions_bindings_service_bus_trigger/07_Connections.md#connections>) in the Service Bus binding reference article.
