---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_storage_q_061312"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Functions to Azure Storage using Visual Studio Code

**Learn page, split into 9 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs-code)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect Azure Functions to an Azure Queue Storage by adding an output binding to your Visual Studio Code project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions lets you connect Azure services and other resources to functions without having to write your own integration code. These *bindings*, which represent both input and output, are declared within the function definition. Data from bindings is provided to the function as parameters. A *trigger* is a special type of input binding. Although a function has only one trigger, it can have multiple input and output bindings. To learn more, see [Azure Functions triggers and bindings concepts](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-triggers-bindings).

In this article, you learn how to use Visual Studio Code to connect Azure Storage to the function you created in the previous quickstart article. The output binding that you add to this function writes data from the HTTP request to a message in an Azure Queue storage queue.

Most bindings require a stored connection string that Functions uses to access the bound service. To make it easier, you use the storage account that you created with your function app. The connection to this account is already stored in an app setting named `AzureWebJobsStorage`.  

>**Note**
>This article currently supports [Node.js v4 for Functions](<../../04_Languages_and_Development/functions_reference_node/_index.md>).

## Sections (read in order)

1. [Configure your local environment](<01_Configure_your_local_environment.md>)
2. [Download the function app settings](<02_Download_the_function_app_settings.md>)
3. [Register binding extensions](<03_Register_binding_extensions.md>)
4. [Add an output binding](<04_Add_an_output_binding.md>)
5. [Add code that uses the output binding](<05_Add_code_that_uses_the_output_bind.md>)
6. [Run the function locally](<06_Run_the_function_locally.md>)
7. [Run the function locally](<07_Run_the_function_locally.md>)
8. [Clean up resources](<08_Clean_up_resources.md>)
9. [Next steps](<09_Next_steps.md>)
