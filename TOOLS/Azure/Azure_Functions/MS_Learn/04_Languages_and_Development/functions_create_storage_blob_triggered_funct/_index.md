---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_create_storage_blob_triggered_funct"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a function in Azure that's triggered by Blob storage

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Azure Functions to create a serverless function that is invoked by items added to a Blob storage container.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Learn how to create a function triggered when files are uploaded to or updated in a Blob storage container.

>**Note**
>In-portal editing is only supported for JavaScript, PowerShell, and C# Script functions.
>Python in-portal editing is supported only when running in the Consumption plan.
>To create a C# Script app that supports in-portal editing, you must choose a runtime **Version** that supports the **in-process model**.  
>
>When possible, you should [develop your functions locally](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local).   
>
>To learn more about the limitations on editing function code in the Azure portal, see [Development limitations in the Azure portal](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-how-to-use-azure-function-app-settings#development-limitations-in-the-azure-portal).

## Sections (read in order)

1. [Prerequisites + Create an Azure Function app](<01_Prerequisites_Create_an_Azure_Func.md>)
2. [Create an Azure Blob storage triggered function](<02_Create_an_Azure_Blob_storage_trigg.md>)
3. [Test the function](<03_Test_the_function.md>)
4. [Clean up resources](<04_Clean_up_resources.md>)
