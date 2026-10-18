---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_storage_queue_vs/02_Register_binding_extensions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect functions to Azure Storage using Visual Studio - Register binding extensions

[← Prerequisites + Download the function app settings](<01_Prerequisites_Download_the_functio.md>) · [Add an output binding →](<03_Add_an_output_binding.md>) · section 2/6 of [Connect functions to Azure Storage using Visual Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to add an output binding to connect your C# class library functions to an Azure Storage queue using Visual Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Because you're using a Queue storage output binding, you need the Storage bindings extension installed before you run the project. Except for HTTP and timer triggers, bindings are implemented as extension packages. 

1. From the **Tools** menu, select **NuGet Package Manager** > **Package Manager Console**. 

1. In the console, run the following [Install-Package](https://learn.microsoft.com/en-us/nuget/tools/ps-ref-install-package) command to install the Storage extensions:

    # [Isolated worker model](#tab/isolated-process)
    ```bash
    Install-Package Microsoft.Azure.Functions.Worker.Extensions.Storage.Queues
    ```
    # [In-process model](#tab/in-process) 

    > **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

    ```bash
    Install-Package Microsoft.Azure.WebJobs.Extensions.Storage 
    ```
    ---

Now, you can add the storage output binding to your project.
