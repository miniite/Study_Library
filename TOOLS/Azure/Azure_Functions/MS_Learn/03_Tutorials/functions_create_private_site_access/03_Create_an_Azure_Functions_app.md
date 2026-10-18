---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_create_private_site_access/03_Create_an_Azure_Functions_app"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Establish Azure Functions private site access - Create an Azure Functions app

[← Configure Azure Bastion](<02_Configure_Azure_Bastion.md>) · [Configure access restrictions →](<04_Configure_access_restrictions.md>) · section 3/6 of [Tutorial: Establish Azure Functions private site access](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn to set up Azure virtual network private site access for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-private-site-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The next step is to create a function app in Azure using the [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>). You deploy your function code to this resource later in the tutorial.

1. In the portal, choose **Add** at the top of the resource group view.
1. Select **Compute > Function App**
1. On the _Basics_ section, use the function app settings as specified in the table below.

    | Setting      | Suggested value  | Description      |
    | ------------ | ---------------- | ---------------- |
    | _Resource Group_ | myResourceGroup | Choose the resource group to contain all the resources for this tutorial.  Using the same resource group for the function app and VM makes it easier to clean up resources when you're done with this tutorial. |
    | _Function App name_ | Globally unique name | Name that identifies your new function app. Valid characters are a-z (case insensitive), 0-9, and -. |
    | _Publish_ | Code | Option to publish code files or a Docker container. |
    | _Runtime stack_ | Preferred language | Choose a runtime that supports your favorite function programming language. |
    | _Region_ | North Central US | Choose a [region](https://azure.microsoft.com/regions/) near you or near other services your functions access. |

    Select the **Next: Hosting >** button.
1. For the _Hosting_ section, select the proper _Storage account_, _Operating system_, and _Plan_ as described in the following table.

    | Setting      | Suggested value  | Description      |
    | ------------ | ---------------- | ---------------- |
    | _Storage account_ | Globally unique name | Create a storage account used by your function app. Storage account names must be between 3 and 24 characters in length and may contain numbers and lowercase letters only. You can also use an existing account, which must meet the [storage account requirements](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/02_Storage_account_requirements.md#storage-account-requirements>). |
    | _Operating system_ | Preferred operating system | An operating system is pre-selected for you based on your runtime stack selection, but you can change the setting if necessary. |
    | _Plan_ | Consumption | The [hosting plan](<../../01_Overview_and_Resources/functions_scale/_index.md>) dictates how the function app is scaled and resources available to each instance. |
1. Select **Review + Create** to review the app configuration selections.
1. Select **Create** to provision and deploy the function app.
