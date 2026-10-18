---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_storage_queue_cl/01_Configure_your_local_environment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Functions to Azure Storage using command line tools - Configure your local environment

[← overview](<_index.md>) · [Add an output binding definition to the function →](<02_Add_an_output_binding_definition_t.md>) · section 1/7 of [Connect Azure Functions to Azure Storage using command line tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to connect Azure Functions to an Azure Storage queue by adding an output binding to your command line project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you begin, you must complete the article, [Quickstart: Create an Azure Functions project from the command line](<../how_to_create_function_azure_cli/_index.md>). If you already cleaned up resources at the end of that article, go through the steps again to recreate the function app and related resources in Azure.  
Before you begin, you must complete the article, [Quickstart: Create an Azure Functions project from the command line](<../how_to_create_function_azure_cli/_index.md>). If you already cleaned up resources at the end of that article, go through the steps again to recreate the function app and related resources in Azure.  
Before you begin, you must complete the article, [Quickstart: Create an Azure Functions project from the command line](<../how_to_create_function_azure_cli/_index.md>). If you already cleaned up resources at the end of that article, go through the steps again to recreate the function app and related resources in Azure.  
Before you begin, you must complete the article, [Quickstart: Create an Azure Functions project from the command line](<../how_to_create_function_azure_cli/_index.md>). If you already cleaned up resources at the end of that article, go through the steps again to recreate the function app and related resources in Azure.  
Before you begin, you must complete the article, [Quickstart: Create an Azure Functions project from the command line](<../how_to_create_function_azure_cli/_index.md>). If you already cleaned up resources at the end of that article, go through the steps again to recreate the function app and related resources in Azure.  
Before you begin, you must complete the article, [Quickstart: Create an Azure Functions project from the command line](<../how_to_create_function_azure_cli/_index.md>). If you already cleaned up resources at the end of that article, go through the steps again to recreate the function app and related resources in Azure.  
Before you begin, complete the article, [Quickstart: Create an Azure Functions project from the command line](<../how_to_create_function_azure_cli/_index.md>). If you already cleaned up resources at the end of that article, go through the steps again to recreate the function app and related resources in Azure.

### Retrieve the Azure Storage connection string

>**Important**
>This article currently shows how to connect to your Azure Storage account by using the connection string, which contains a shared secret key. Using a connection string makes it easier for you to verify data updates in the storage account. For the best security, you should instead use managed identities when connecting to your storage account. For more information, see [Manage connections](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/_index.md>).

Earlier, you created an Azure Storage account for function app's use. The connection string for this account is stored securely in app settings in Azure. By downloading the setting into the *local.settings.json* file, you can use the connection to write to a Storage queue in the same account when running the function locally.

1. From the root of the project, run the following command, replacing `<APP_NAME>` with the name of your function app from the previous step. This command overwrites any existing values in the file.

    ```
    func azure functionapp fetch-app-settings <APP_NAME>
    ```

1. Open *local.settings.json* file and locate the value named `AzureWebJobsStorage`, which is the Storage account connection string. You use the name `AzureWebJobsStorage` and the connection string in other sections of this article.

> **Important**
> Because the *local.settings.json* file contains secrets downloaded from Azure, always exclude this file from source control. The *.gitignore* file created with a local functions project excludes the file by default.

## Register binding extensions

Except for HTTP and timer triggers, bindings are implemented as extension packages. Run the following [dotnet add package](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-add-package) command in the Terminal window to add the Storage extension package to your project.

**Isolated process**
```bash
dotnet add package Microsoft.Azure.Functions.Worker.Extensions.Storage.Queues --prerelease
```
**In-process**
```bash
dotnet add package Microsoft.Azure.WebJobs.Extensions.Storage 
```
---
Now, you can add the storage output binding to your project.
