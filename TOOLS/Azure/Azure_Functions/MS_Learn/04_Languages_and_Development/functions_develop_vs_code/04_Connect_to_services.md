---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs_code/04_Connect_to_services"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions by using Visual Studio Code - Connect to services

[← Add a function to your project](<03_Add_a_function_to_your_project.md>) · [Sign in to Azure →](<05_Sign_in_to_Azure.md>) · section 4/16 of [Develop Azure Functions by using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/16)** - Learn how to develop and test Azure Functions by using the Azure Functions extension for Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can connect your function to other Azure services by adding input and output bindings. Bindings connect your function to other services without you having to write the connection code. 

For example, the way that you define an output binding that writes data to a storage queue depends on your process model:

**Isolated process**

1. If necessary, [add a reference to the package that supports your binding extension](#install-binding-extensions).

1. Update the function method to add an attribute that defines the binding parameter, like `QueueOutput` for a queue output binding. You can use a `MultiResponse` object to return multiple messages or multiple output streams. 

**In-process**

1. If necessary, [add a reference to the package that supports your binding extension](#install-binding-extensions).

1. Update the function method to add an attribute that defines the binding parameter, such as `Queue` for a Queue binding. You can use an `ICollector<T>` type to represent a collection of messages.

---

For example, to add an output binding that writes data to a storage queue, update the function method to add a binding parameter defined by using the [`QueueOutput`](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.queueoutput) annotation. The [`OutputBinding<T>`](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.outputbinding) object represents the messages that are written to an output binding when the function completes.
For example, the way that you define the output binding that writes data to a storage queue depends on your Node.js model version:

**v4**

Using the Node.js v4 model, you must manually add a `return:` option in the function definition by using the `storageQueue` function on the `output` object. This function defines the storage queue to write the `return` output. The output is written when the function completes. 

**v3**

Visual Studio Code lets you add bindings to your function.json file by following a convenient set of prompts. 

To add a binding, open the command pallet (F1) and type **Azure Functions: add binding...**, choose the function for the new binding, and then follow the prompts, which vary depending on the type of binding being added to the function. 

The following are example prompts to define a new storage output binding:

| Prompt | Value | Description |
| -------- | ----- | ----------- |
| **Select binding direction** | `out` | The binding is an output binding. |
| **Select binding with direction** | `Azure Queue Storage` | The binding is an Azure Storage queue binding. |
| **The name used to identify this binding in your code** | `msg` | Name that identifies the binding parameter referenced in your code. |
| **The queue to which the message will be sent** | `outqueue` | The name of the queue that the binding writes to. When the *queueName* doesn't exist, the binding creates it on first use. |
| **Select setting from "local.settings.json"** | `MyStorageConnection` | The name of an application setting that contains the connection string for the storage account. The `AzureWebJobsStorage` setting contains the connection string for the storage account you created with the function app. |

You can also right-click (Ctrl+click on macOS) directly on the **function.json** file in your function folder, select **Add binding**, and follow the same prompts.

In this example, the following binding is added to the `bindings` array in your function.json file:

```json
{
    "type": "queue",
    "direction": "out",
    "name": "msg",
    "queueName": "outqueue",
    "connection": "MyStorageConnection"
}
```

--- 

Visual Studio Code lets you add bindings to your function.json file by following a convenient set of prompts. 

To add a binding, open the command pallet (F1) and type **Azure Functions: add binding...**, choose the function for the new binding, and then follow the prompts, which vary depending on the type of binding being added to the function. 

The following are example prompts to define a new storage output binding:

| Prompt | Value | Description |
| -------- | ----- | ----------- |
| **Select binding direction** | `out` | The binding is an output binding. |
| **Select binding with direction** | `Azure Queue Storage` | The binding is an Azure Storage queue binding. |
| **The name used to identify this binding in your code** | `msg` | Name that identifies the binding parameter referenced in your code. |
| **The queue to which the message will be sent** | `outqueue` | The name of the queue that the binding writes to. When the *queueName* doesn't exist, the binding creates it on first use. |
| **Select setting from "local.settings.json"** | `MyStorageConnection` | The name of an application setting that contains the connection string for the storage account. The `AzureWebJobsStorage` setting contains the connection string for the storage account you created with the function app. |

You can also right-click (Ctrl+click on macOS) directly on the **function.json** file in your function folder, select **Add binding**, and follow the same prompts.

In this example, the following binding is added to the `bindings` array in your function.json file:

```json
{
    "type": "queue",
    "direction": "out",
    "name": "msg",
    "queueName": "outqueue",
    "connection": "MyStorageConnection"
}
```

For example, the way you define the output binding that writes data to a storage queue depends on your Python model version:

**v2**

Use the `@queue_output` decorator on the function to define a named binding parameter for the output to the storage queue. The `func.Out` parameter defines what output is written. 

**v1**

Visual Studio Code lets you add bindings to your function.json file by following a convenient set of prompts. 

To add a binding, open the command pallet (F1) and type **Azure Functions: add binding...**, choose the function for the new binding, and then follow the prompts, which vary depending on the type of binding being added to the function. 

The following are example prompts to define a new storage output binding:

| Prompt | Value | Description |
| -------- | ----- | ----------- |
| **Select binding direction** | `out` | The binding is an output binding. |
| **Select binding with direction** | `Azure Queue Storage` | The binding is an Azure Storage queue binding. |
| **The name used to identify this binding in your code** | `msg` | Name that identifies the binding parameter referenced in your code. |
| **The queue to which the message will be sent** | `outqueue` | The name of the queue that the binding writes to. When the *queueName* doesn't exist, the binding creates it on first use. |
| **Select setting from "local.settings.json"** | `MyStorageConnection` | The name of an application setting that contains the connection string for the storage account. The `AzureWebJobsStorage` setting contains the connection string for the storage account you created with the function app. |

You can also right-click (Ctrl+click on macOS) directly on the **function.json** file in your function folder, select **Add binding**, and follow the same prompts.

In this example, the following binding is added to the `bindings` array in your function.json file:

```json
{
    "type": "queue",
    "direction": "out",
    "name": "msg",
    "queueName": "outqueue",
    "connection": "MyStorageConnection"
}
```

--- 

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
