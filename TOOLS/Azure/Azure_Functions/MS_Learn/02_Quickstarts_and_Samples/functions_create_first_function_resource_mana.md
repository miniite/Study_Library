---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_first_function_resource_mana"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-resource-manager"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create and deploy Azure Functions resources from an ARM template

**Learn page** · `quickstart` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-resource-manager)

<!-- explainer:start -->
> **From Microsoft Learn** - Create and deploy to Azure a simple HTTP triggered serverless function by using an Azure Resource Manager template (ARM template).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-resource-manager](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-resource-manager); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this article, you use an Azure Resource Manager template (ARM template) to create a function app in a Flex Consumption plan in Azure, along with its required Azure resources. The function app provides a serverless execution context for your function code executions. The app uses Microsoft Entra ID with managed identities to connect to other Azure resources.    

Completing this quickstart incurs a small cost of a few USD cents or less in your Azure account. 

If your environment meets the prerequisites and you're familiar with using ARM templates, select the **Deploy to Azure** button. The template opens in the Azure portal.



After you create the function app, you can deploy your Azure Functions project code to that app. A final code deployment step is outside the scope of this quickstart article.

## Prerequisites

### Azure account 

Before you begin, you must have an Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

## Review the template

The template used in this quickstart is from [Azure Quickstart Templates](https://learn.microsoft.com/en-us/samples/azure/azure-quickstart-templates/function-app-flex-managed-identities/).

This template creates these Azure resources needed by a function app that securely connects to Azure services:

+ [**Microsoft.Web/sites**](https://learn.microsoft.com/en-us/azure/templates/microsoft.web/sites): creates your function app.
+ [**Microsoft.Web/serverfarms**](https://learn.microsoft.com/en-us/azure/templates/microsoft.web/serverfarms): creates a serverless Flex Consumption hosting plan for your app.
+ [**Microsoft.Storage/storageAccounts**](https://learn.microsoft.com/en-us/azure/templates/microsoft.storage/storageaccounts): creates an Azure Storage account, which is required by Functions.
+ [**Microsoft.Insights/components**](https://learn.microsoft.com/en-us/azure/templates/microsoft.insights/components): creates an Application Insights instance for monitoring your app. 
+ [**Microsoft.OperationalInsights/workspaces**](https://learn.microsoft.com/en-us/azure/templates/microsoft.operationalinsights/workspaces): creates a workspace required by Application Insights.
+ [**Microsoft.ManagedIdentity/userAssignedIdentities**](https://learn.microsoft.com/en-us/azure/templates/microsoft.managedidentity/userassignedidentities): creates a user-assigned managed identity that's used by the app to authenticate with other Azure services using Microsoft Entra. 
+ [**Microsoft.Authorization/roleAssignments**](https://learn.microsoft.com/en-us/azure/templates/microsoft.authorization/roleassignments): creates role assignments to the user-assigned managed identity, which provide the app with least-privilege access when connecting to other Azure services.

Deployment considerations:

+ The storage account is used to store important app data, including the application code deployment package. This deployment creates a storage account that is accessed using Microsoft Entra ID authentication and managed identities. Identity access is granted on a least-permissions basis.
+ The Bicep file defaults to creating a C# app that uses .NET 8 in an isolated process. For other languages, use the `functionAppRuntime` and `functionAppRuntimeVersion` parameters to specify the specific language and version on which to run your app. Make sure to select your programming language at the [top](#top) of the article.

## Deploy the template

These scripts are designed for and tested in [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/azure-functions/../cloud-shell/overview). Choose **Try It** to open a Cloud Shell instance right in your browser. When prompted, enter the name of a region that [supports the Flex Consumption plan](<../06_Hosting_Scale_and_Networking/flex_consumption_how_to/18_View_currently_supported_regions.md#view-currently-supported-regions>), such as `eastus` or `northeurope`.

**Azure CLI**

**Azure PowerShell**

---

When the deployment finishes, you should see a message indicating the deployment succeeded.

## Visit function app welcome page

1. Use the output from the previous validation step to retrieve the unique name created for your function app.

1. Open a browser and enter the following URL: **\<https://<appName.azurewebsites.net\>**. Make sure to replace **<\appName\>** with the unique name created for your function app.

    When you visit the URL, you should see a page like this:

    ![Function app welcome page](<../_media/function_app_bicep_cce939.png>)

## Clean up resources

Now that you have deployed a function app and related resources to Azure, can continue to the next step of publishing project code to your app. Otherwise, use these commands to delete the resources, when you no longer need them. 

**Azure CLI**

```azurecli-interactive
az group delete --name exampleRG
```

**Azure PowerShell**

```azurepowershell-interactive
Remove-AzResourceGroup -Name exampleRG
```

---

You can also remove resources by using the [Azure portal](https://portal.azure.com).

## Next steps

You can now deploy a code project to the function app resources you created in Azure. 

You can create, verify, and deploy a code project to your new function app from these local environments:

**Command prompt**

1. [Create the local code project](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-run-local#create-your-local-project)
1. [Verify locally](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-run-local#run-a-local-function)
1. [Publish to Azure](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-run-local#publish)

**Visual Studio Code**

1. [Create the local code project](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs-code#create-an-azure-functions-project)
1. [Verify locally](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs-code#run-functions-locally)
1. [Publish to Azure](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs-code#republish-project-files)
 
**Visual Studio**

1. [Create the local code project](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs#create-an-azure-functions-project)
1. [Verify locally](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs#run-functions-locally)
1. [Publish to Azure](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs#publish-to-azure)

---
