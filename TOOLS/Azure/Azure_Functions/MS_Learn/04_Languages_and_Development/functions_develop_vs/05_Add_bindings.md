---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs/05_Add_bindings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions using Visual Studio - Add bindings

[← Add a function to your project](<04_Add_a_function_to_your_project.md>) · [Run functions locally →](<06_Run_functions_locally.md>) · section 5/11 of [Develop Azure Functions using Visual Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Find out how to use Azure Functions Tools for Visual Studio 2022 to develop and test C# class library function apps and publish them to Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As with triggers, input and output bindings are added to your function as binding attributes. To add bindings to a function, take the following steps:

1. Make sure you [configure the project for local development](#configure-the-project-for-local-development).

1. Add the appropriate NuGet extension package for each specific binding. For binding-specific NuGet package requirements, see the reference article for the binding. For example, for package requirements for the Azure Event Hubs trigger, see [Azure Event Hubs trigger and bindings for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs/_index.md>).

1. Use the following command in the Package Manager Console to install a specific package:

   ::: zone pivot="isolated" 
   ```powershell
   Install-Package Microsoft.Azure.Functions.Worker.Extensions.<BINDING_TYPE> -Version <TARGET_VERSION>
   ```
   ::: zone-end  
   ::: zone pivot="in-proc" 
   ```powershell
   Install-Package Microsoft.Azure.WebJobs.Extensions.<BINDING_TYPE> -Version <TARGET_VERSION>
   ```
   ::: zone-end  
   In this code, replace `<BINDING_TYPE>` with the specific name of the binding extension, and replace `<TARGET_VERSION>` with a specific version of the package, such as `4.0.0`. Valid versions are listed on the individual package pages at [NuGet.org](https://nuget.org). 

1. If there are app settings that the binding needs, add them to the `Values` collection in the [local setting file](<../functions_develop_local/03_Local_project_files.md#local-settings-file>). 

   The function uses these values when it runs locally. When the function runs in the function app in Azure, it uses the [function app settings](#function-app-settings). Visual Studio makes it easy to [publish local settings to Azure](#function-app-settings).

1. Add the appropriate binding attribute to the method signature. In the following code, a queue message triggers the `Run` function. The output binding then creates a new queue message with the same text in a different queue.

   ::: zone pivot="isolated" 
   ```csharp
    public class QueueTrigger
   {
       private readonly ILogger _logger;
    
       public QueueTrigger(ILoggerFactory loggerFactory)
       {
           _logger = loggerFactory.CreateLogger<QueueTrigger>();
       }
    
       [Function("CopyQueueMessage")]
       [QueueOutput("myqueue-items-destination", Connection = "QueueStorage")]
       public string Run([QueueTrigger("myqueue-items-source", Connection = "QueueStorage")] string myQueueItem)
       {
           _logger.LogInformation($"C# Queue trigger function processed: {myQueueItem}");
           return myQueueItem;
       }
   }
   ```

   The `QueueOutput` attribute defines the binding on the method. For multiple output bindings, you instead place this attribute on a string property of the returned object. For more information, see [Multiple output bindings](<../dotnet_isolated_process_guide/13_Bindings.md#multiple-output-bindings>). 
   ::: zone-end  
   ::: zone pivot="in-proc" 
   ```csharp
   public static class SimpleExampleWithOutput
   {
       [FunctionName("CopyQueueMessage")]
       public static void Run(
           [QueueTrigger("myqueue-items-source", Connection = "QueueStorage")] string myQueueItem, 
           [Queue("myqueue-items-destination", Connection = "QueueStorage")] out string myQueueItemCopy,
           ILogger log)
       {
           log.LogInformation($"CopyQueueMessage function processed: {myQueueItem}");
           myQueueItemCopy = myQueueItem;
       }
   }
   ```

   The `Queue` attribute on the `out` parameter defines the output binding.
   ::: zone-end  

   The connection to Queue Storage is obtained from the `QueueStorage` setting. For more information, see the reference article for the specific binding. 

For a full list of the bindings supported by Functions, see [Supported bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/02_Supported_bindings.md#supported-bindings>). For a more complete example of this scenario, see [Connect functions to Azure Storage using Visual Studio](<../../02_Quickstarts_and_Samples/functions_add_output_binding_storage_queue_vs/_index.md>).
