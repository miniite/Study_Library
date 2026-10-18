---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/configure_networking_how_to/02_Secure_storage_during_function_app"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to use a secured storage account with Azure Functions - Secure storage during function app creation

[← Restrict your storage account to a virtual network](<01_Restrict_your_storage_account_to_a.md>) · [Secure storage for an existing function app →](<03_Secure_storage_for_an_existing_fun.md>) · section 2/3 of [How to use a secured storage account with Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use a secured storage account in a virtual network as the default storage account for a function app in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create a function app, along with a new storage account that is secured behind a virtual network. The following sections show you how to create these resources by using either the Azure portal or by using deployment templates.

**Azure portal**

Complete the steps in [Create a function app in a Premium plan](<../../03_Tutorials/functions_create_vnet/01_Create_a_function_app_in_a_Premium.md#create-a-function-app-in-a-premium-plan>). This section of the virtual networking tutorial shows you how to create a function app that connects to storage over private endpoints.

> **Note**
> When you create your function app in the Azure portal, you can also choose an existing secured storage account in the **Storage** tab. However, you must configure the appropriate networking on the function app so that it can connect through the virtual network used to secure the storage account. If you don't have permissions to configure networking or you haven't fully prepared your network, select **Configure networking after creation** in the **Networking** tab. You can configure networking for your new function app in the portal under **Settings** > **Networking**.

**Deployment templates**

Use Bicep files or Azure Resource Manager (ARM) templates to create a secured function app and storage account resources. When you create a secured storage account in an automated deployment, you must set the `vnetContentShareEnabled` site property, create the file share as part of your deployment, and set the `WEBSITE_CONTENTSHARE` app setting to the name of the file share. For more information, including links to example deployments, see [Secured deployments](<../../04_Languages_and_Development/functions_infrastructure_as_code/13_Secured_deployments.md#secured-deployments>).

---
