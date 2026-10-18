---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_storage_queue_vs/03_Add_an_output_binding"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect functions to Azure Storage using Visual Studio - Add an output binding

[← Register binding extensions](<02_Register_binding_extensions.md>) · [Add code that uses the output binding →](<04_Add_code_that_uses_the_output_bind.md>) · section 3/6 of [Connect functions to Azure Storage using Visual Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to add an output binding to connect your C# class library functions to an Azure Storage queue using Visual Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-vs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In a C# project, the bindings are defined as binding attributes on the function method. Specific definitions depend on whether your app runs in-process (C# class library) or in an isolated worker process.

**Isolated worker model**

Open the *HttpExample.cs* project file and add the following `MultiResponse` class:

The `MultiResponse` class allows you to write to a storage queue named `outqueue` and an HTTP success message. Multiple messages could be sent to the queue because the `QueueOutput` attribute is applied to a string array.

The `Connection` property sets the connection string for the storage account. In this case, you could omit `Connection` because you're already using the default storage account.

**In-process model**

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

Open the *HttpExample.cs* project file and add the following parameter to the `Run` method definition:

The `msg` parameter is an `ICollector<T>` type, representing a collection of messages written to an output binding when the function completes. In this case, the output is a storage queue named `outqueue`. The `StorageAccountAttribute` sets the connection string for the storage account. This attribute indicates the setting that contains the storage account connection string and can be applied at the class, method, or parameter level. In this case, you could omit `StorageAccountAttribute` because you're already using the default storage account.

The Run method definition must now look like the following code:  

---
