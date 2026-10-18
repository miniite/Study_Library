---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_best_practices/02_Configure_storage_correctly"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for reliable Azure Functions - Configure storage correctly

[← Choose the correct hosting plan](<01_Choose_the_correct_hosting_plan.md>) · [Optimize deployments →](<03_Optimize_deployments.md>) · section 2/7 of [Best practices for reliable Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn best practices for designing, deploying, and maintaining efficient function code running in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices](https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Functions requires a storage account be associated with your function app. The Functions host uses the storage account connection for operations such as managing triggers and logging function executions. It's also used when dynamically scaling function apps. For more information, see [Storage considerations for Azure Functions](<../storage_considerations/_index.md>).

A misconfigured file system or storage account in your function app can affect the performance and availability of your functions. For help with troubleshooting an incorrectly configured storage account, see the [storage troubleshooting](<../functions_recover_storage_account/_index.md>) article.

### Storage connection settings

Function apps that scale dynamically can run either from an Azure Files endpoint in your storage account or from the file servers associated with your scaled-out instances. This behavior is controlled by the following application settings:

- [WEBSITE_CONTENTAZUREFILECONNECTIONSTRING](<../../11_Reference/functions_app_settings/_index.md>)
- [WEBSITE_CONTENTSHARE](<../../11_Reference/functions_app_settings/_index.md>)

The Premium plan and the Consumption plan on Windows support these settings. The Flex Consumption plan doesn't require these settings and uses a Blob storage container to host deployment packages instead of an Azure Files share.

When you create your function app in the Azure portal or by using Azure CLI or Azure PowerShell, you create these settings for your function app when needed. When you create your resources from an Azure Resource Manager template (ARM template), you need to also include `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` in the template.

On your first deployment using an ARM template, don't include `WEBSITE_CONTENTSHARE`, which is generated for you.

You can use the following ARM template examples to help correctly configure these settings:

- [Consumption plan](https://azure.microsoft.com/resources/templates/function-app-create-dynamic/)
- [Dedicated plan](https://azure.microsoft.com/resources/templates/function-app-create-dedicated/)
- [Premium plan with VNET integration](https://azure.microsoft.com/resources/templates/function-premium-vnet-integration/)
- [Consumption plan with a deployment slot](https://azure.microsoft.com/resources/templates/function-app-create-dynamic-slot/)

> **Important**
> The Azure Files service doesn't currently support identity-based connections. The Flex Consumption plan fully supports managed identities. For more information, see [Create an app without Azure Files](<../storage_considerations/07_Create_an_app_without_Azure_Files.md#create-an-app-without-azure-files>).

### Storage account configuration

When creating a function app, you must create or link to a general-purpose Azure Storage account that supports Blob, Queue, and Table storage. Functions relies on Azure Storage for operations such as managing triggers and logging function executions. The storage account connection string for your function app is found in the `AzureWebJobsStorage` and `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` application settings.

Keep in mind the following considerations when creating this storage account:

- To reduce latency, create the storage account in the same region as the function app.

- To improve performance in production, use a separate storage account for each function app. This aspect is especially true with Durable Functions and Event Hubs triggered functions.

- For Event Hubs triggered functions, don't use an account with [Data Lake Storage enabled](https://github.com/Azure/azure-functions-eventhubs-extension/issues/81).

### Handling large data sets

When running on Linux, you can add extra storage by mounting a file share. Mounting a share is a convenient way for a function to process a large existing data set. For more information, see [Mount file shares](<../storage_considerations/08_Mount_file_shares.md#mount-file-shares>).

## Organize your functions

As part of your solution, you likely develop and publish multiple functions. These functions are often combined into a single function
app, but they can also run in separate function apps. In Premium and Dedicated (App Service) hosting plans, multiple function apps can also share the same resources by running in the same plan. How you group your functions and function apps can affect the performance, scaling, configuration, deployment, and security of your overall solution.

For Consumption and Premium plan, all functions in a function app are dynamically scaled together.

For more information on how to organize your functions, see [Function organization best practices](<../performance_reliability/05_Function_organization_best_practic.md#function-organization-best-practices>).
