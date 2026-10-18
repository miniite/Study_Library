---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_storage_queue_vs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect functions to Azure Storage using Visual Studio

**Learn page, split into 6 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to add an output binding to connect your C# class library functions to an Azure Storage queue using Visual Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions lets you connect Azure services and other resources to functions without having to write your own integration code. These *bindings*, which represent both input and output, are declared within the function definition. Data from bindings is provided to the function as parameters. A *trigger* is a special type of input binding. Although a function has only one trigger, it can have multiple input and output bindings. To learn more, see [Azure Functions triggers and bindings concepts](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-triggers-bindings).

This article shows you how to use Visual Studio to connect the function you created in the [previous quickstart article] to Azure Storage. The output binding that you add to this function writes data from the HTTP request to a message in an Azure Queue storage queue. 

Most bindings require a stored connection string that Functions uses to access the bound service. To make it easier, you use the Storage account that you created with your function app. The connection to this account is already stored in an app setting named `AzureWebJobsStorage`.

## Sections (read in order)

1. [Prerequisites + Download the function app settings](<01_Prerequisites_Download_the_functio.md>)
2. [Register binding extensions](<02_Register_binding_extensions.md>)
3. [Add an output binding](<03_Add_an_output_binding.md>)
4. [Add code that uses the output binding](<04_Add_code_that_uses_the_output_bind.md>)
5. [Run the function locally](<05_Run_the_function_locally.md>)
6. [Clean up resources](<06_Clean_up_resources.md>)
