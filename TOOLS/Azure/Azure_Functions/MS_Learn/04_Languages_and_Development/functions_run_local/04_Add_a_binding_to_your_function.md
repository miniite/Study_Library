---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_run_local/04_Add_a_binding_to_your_function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions locally by using Core Tools - Add a binding to your function

[← Create a function](<03_Create_a_function.md>) · [Start the Functions runtime →](<05_Start_the_Functions_runtime.md>) · section 4/12 of [Develop Azure Functions locally by using Core Tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/12)** - Learn how to code and test Azure Functions from the command prompt or terminal on your local computer before you deploy them to run them on Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Functions provides a set of service-specific input and output bindings, which make it easier for your function to connection to other Azure services without having to use the service-specific client SDKs. For more information, see [Azure Functions triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>).

To add an input or output binding to an existing function, you must manually update the function definition. 

The following example shows the function definition after adding a [Queue Storage output binding](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-output) to an [HTTP triggered function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-http-webhook-trigger):  
**Isolated process**
Because an HTTP triggered function also returns an HTTP response, the function returns a `MultiResponse` object, which represents both the HTTP and queue output.

```csharp
[Function("HttpExample")]
public MultiResponse Run([HttpTrigger(AuthorizationLevel.Function, "get", "post")] HttpRequest req)
```

This example is the definition of the `MultiResponse` object that includes the output binding:

```csharp
public class MultiResponse
{
    [QueueOutput("outqueue",Connection = "AzureWebJobsStorage")]
    public string[] Messages { get; set; }
    public IActionResult HttpResponse { get; set; }
}
```

This example uses [ASP.NET Core integration](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#aspnet-core-integration). If you aren't using ASP.NET Core integration, you need to change `HttpRequest` to `HttpRequestData` and `IActionResult` to `HttpResponseData`.

**In-process**

---
Messages are sent to the queue when the function completes. The way you define the output binding depends on your process model. For more information, including links to example binding code that you can refer to, see [Add bindings to a function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/add-bindings-existing-function#manually-add-bindings-based-on-examples).  

  
For more information, including links to example binding code that you can refer to, see [Add bindings to a function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/add-bindings-existing-function#manually-add-bindings-based-on-examples).  
**v4**

**v3**

--- 

The way you define the output binding depends on the version of your Node.js model. For more information, including links to example binding code that you can refer to, see [Add bindings to a function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/add-bindings-existing-function#manually-add-bindings-based-on-examples).   

For more information, including links to example binding code that you can refer to, see [Add bindings to a function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/add-bindings-existing-function#manually-add-bindings-based-on-examples).   
**v2**

**v1**

---

The way you define the output binding depends on the version of your Python model. For more information, including links to example binding code that you can refer to, see [Add bindings to a function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/add-bindings-existing-function#manually-add-bindings-based-on-examples).   
**v4**

**v3**

--- 

The way you define the output binding depends on the version of your Node.js model. For more information, including links to example binding code that you can refer to, see [Add bindings to a function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/add-bindings-existing-function#manually-add-bindings-based-on-examples).

The following considerations apply when adding bindings to a function:
+ For languages that define functions using the _function.json_ configuration file, Visual Studio Code simplifies the process of  adding bindings to an existing function definition. For more information, see [Connect functions to Azure services using bindings](<../add_bindings_existing_function/01_Local_development.md#visual-studio-code>). 
+ When you add bindings that connect to a service, you must also add an application setting that references a connection string or managed identity to the *local.settings.json* file. For more information, see [Work with app settings locally](#local-settings).  
+ When you add a supported binding, the extension should already be installed when your app uses extension bundle. For more information, see [extension bundles](<../../05_Triggers_and_Bindings/extension_bundles/_index.md>).
+ When you add a binding that requires a new binding extension, you must also add a reference to that specific binding extension in your C# project. 
For more information, including links to example binding code that you can refer to, see [Add bindings to a function](<../add_bindings_existing_function/01_Local_development.md#manually-add-bindings-based-on-examples>).  
For more information, including links to example binding code that you can refer to, see [Add bindings to a function](<../add_bindings_existing_function/01_Local_development.md#manually-add-bindings-based-on-examples>).  
For more information, including links to example binding code that you can refer to, see [Add bindings to a function](<../add_bindings_existing_function/01_Local_development.md#manually-add-bindings-based-on-examples>).   
For more information, including links to example binding code that you can refer to, see [Add bindings to a function](<../add_bindings_existing_function/01_Local_development.md#manually-add-bindings-based-on-examples>).   
For more information, including links to example binding code that you can refer to, see [Add bindings to a function](<../add_bindings_existing_function/01_Local_development.md#manually-add-bindings-based-on-examples>).   
For more information, including links to example binding code that you can refer to, see [Add bindings to a function](<../add_bindings_existing_function/01_Local_development.md#manually-add-bindings-based-on-examples>).
