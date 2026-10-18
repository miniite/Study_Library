---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_storage_q_061312/03_Register_binding_extensions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Functions to Azure Storage using Visual Studio Code - Register binding extensions

[← Download the function app settings](<02_Download_the_function_app_settings.md>) · [Add an output binding →](<04_Add_an_output_binding.md>) · section 3/9 of [Connect Azure Functions to Azure Storage using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Learn how to connect Azure Functions to an Azure Queue Storage by adding an output binding to your Visual Studio Code project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Because you're using a Queue storage output binding, you must have the Storage bindings extension installed before you run the project.

Your project is configured to use [extension bundles](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/extension-bundles), which automatically install a predefined set of extension packages.  

You enable extension bundles in the *host.json* file at the root of the project. This file should contain the following `extensionBundle` element:

Now, you can add the storage output binding to your project.

Your project is configured to use [extension bundles](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/extension-bundles), which automatically install a predefined set of extension packages.  

You enable extension bundles in the *host.json* file at the root of the project. This file should contain the following `extensionBundle` element:

Now, you can add the storage output binding to your project.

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
