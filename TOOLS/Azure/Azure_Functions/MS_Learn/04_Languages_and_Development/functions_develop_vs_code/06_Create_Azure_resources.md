---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs_code/06_Create_Azure_resources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions by using Visual Studio Code - Create Azure resources

[← Sign in to Azure](<05_Sign_in_to_Azure.md>) · [Create an Azure Container Apps deployment →](<07_Create_an_Azure_Container_Apps_dep.md>) · section 6/16 of [Develop Azure Functions by using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/16)** - Learn how to develop and test Azure Functions by using the Azure Functions extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you can publish your Functions project to Azure, you must have a function app and related resources in your Azure subscription to run your code. The function app provides an execution context for your functions. When you publish from Visual Studio Code to a function app in Azure, the project is packaged and deployed to the selected function app in your Azure subscription.

When you create a function app in Azure, you can choose either a quick function app create path using defaults or a path that gives you advanced options, such as using existing Azure resources. This way, you have more control over creating the remote resources.

**Quick create**

In this section, you create a function app in the Flex Consumption plan along with related resources in your Azure subscription. Many of the resource creation decisions are made for you based on default behaviors. For more control over the created resources, you must instead [create your function app with advanced options](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs-code#publish-to-azure).

1. In Visual Studio Code, select F1 to open the command palette. At the prompt (`>`), enter and then select **Azure Functions: Create Function App in Azure**.

1. At the prompts, provide the following information:

    |Prompt|Action|
    |--|--|
    |**Select subscription**| Select the Azure subscription to use. The prompt doesn't appear when you have only one subscription visible under **Resources**. |
    |**Enter a new function app name**| Enter a globally unique name that's valid in a URL path. The name you enter is validated to make sure that it's unique in Azure Functions. |
    |**Select a location for new resources**| Select an Azure region. For better performance, select a [region](https://azure.microsoft.com/explore/global-infrastructure/geographies/) near you. Only regions supported by Flex Consumption plans are displayed. |
    |**Select a runtime stack**| Select the language version you currently run locally. |
    | **Select resource authentication type** | Select **Managed identity**, which is the most secure option for connecting to the [default host storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/storage-considerations#storage-account-guidance). |

    In the **Azure: Activity Log** panel, the Azure extension shows the status of individual resources as they're created in Azure.

    ![Screenshot that shows the log of Azure resource creation.](<../../_media/resource_activity_log_fe985b.png>)

1. When the function app is created, the following related resources are created in your Azure subscription. The resources are named based on the name you entered for your function app.

    + A [resource group](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-resource-manager/management/overview), which is a logical container for related resources.
+ A function app, which provides the environment for executing your function code. A function app lets you group functions as a logical unit for easier management, deployment, and sharing of resources within the same hosting plan.
+ An Azure App Service plan, which defines the underlying host for your function app.
+ A standard [Azure Storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/storage/common/storage-account-create), which is used by the Functions host to maintain state and other information about your function app.
+ An Application Insights instance that's connected to the function app, and which tracks the use of your functions in the app.
+ A user-assigned managed identity that's added to the [Storage Blob Data Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#storage-blob-data-contributor) role in the new default host storage account.

    A notification is displayed after your function app is created and the deployment package is applied.

    > **Tip**
> By default, the Azure resources required by your function app are created based on the name you enter for your function app. By default, the resources are created with the function app in the same, new resource group. If you want to customize the names of the associated resources or reuse existing resources, [publish the project with advanced create options](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs-code#publish-to-azure).

**Advanced options**

You can't use the [quick create](<_index.md>) if you want more control over the function app that gets created, such as using an existing resource group, storage account, or Application Insights instance. These steps create a function app with the ability to use existing Azure resources:

1. In the command palette, enter **Azure Functions: Create function app in Azure...(Advanced)**.

1. If you're not signed in, you're prompted to **Sign in to Azure**. You can also **Create a free Azure account**. After signing in from the browser, go back to Visual Studio Code.

1. Follow the prompts and provide this information:

   | Prompt |  Selection |
   | ------ |  --------- |
   | **Enter a globally unique name for the new function app** | Type a globally unique name that identifies your new function app and then select Enter. Valid characters for a function app name are `a-z`, `0-9`, and `-`. |
   | **Select a hosting plan** | Choose **Flex Consumption**, which is the recommended [hosting plan](<../../01_Overview_and_Resources/functions_scale/_index.md>) for serverless hosting. |
   | **Select a location for new resources** | Select a location in a [region](https://azure.microsoft.com/regions/) near you or near other services that your functions access. If you chose an existing resource group, that location is used and you don't see this prompt. |
   | **Select a runtime stack**| Select the language version you currently run locally. |
   | **Select an instance size** | Select **512** or a larger size. You can always [change the instance size](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/13_Configure_instance_memory.md#configure-instance-memory>) at a later time. |
   | **Enter the maximum instance count** | Select the default value of **100**, which limits the total scale-out of your app. You can also choose a different value between 1 and 1,000.  |
   | **Select a resource group**  | Select **Create new resource group** and accept the default or enter another name for the new group that's unique in your subscription.| 
   | **Select resource authentication type** | Select **Managed identity** so that your app connects to remote resources by using Microsoft Entra ID authentication instead of using shared secrets (connection strings and keys), which are less secure. |
   | **Select a user assigned identity** | Select **Create new user-assigned identity**. | 
   | **Select a storage account** | Choose **Create new storage account**, and at the prompt, enter a globally unique name for the new storage account used by your function app. Storage account names must be between 3 and 24 characters long and can contain only numbers and lowercase letters. You can also select an existing account. |
   | **Select an Application Insights resource for your app** | Choose **Create new Application Insights resource**, and at the prompt, enter a name for the instance used to store runtime data from your functions. |

   A notification appears after your function app is created, and the deployment package is applied. To view the creation and deployment results, including the Azure resources that you created, select **View Output** in this notification.

---
