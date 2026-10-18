---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_triggers_bindings/01_Trigger_and_binding_definitions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions triggers and bindings - Trigger and binding definitions

[← overview](<_index.md>) · [Supported bindings →](<02_Supported_bindings.md>) · section 1/6 of [Azure Functions triggers and bindings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to use triggers and bindings to connect your Azure function to online events and cloud-based services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example shows an HTTP-triggered function with an output binding that writes a message to an Azure Storage queue.

For C# class library functions, you configure triggers and bindings by decorating methods and parameters with C# attributes. The specific attribute that you apply might depend on the C# runtime model:

**Isolated worker model**

You define the HTTP trigger (`HttpTrigger`) on the `Run` method for a function named `HttpExample` that returns a `MultiResponse` object:

This example shows the `MultiResponse` object definition. The object definition returns `HttpResponse` to the HTTP request and writes a message to a storage queue by using a `QueueOutput` binding:

For more information, see the [C# guide for isolated worker models](<../../04_Languages_and_Development/dotnet_isolated_process_guide/10_Methods_recognized_as_functions.md#methods-recognized-as-functions>).

**In-process model**

You define the HTTP trigger (`HttpTrigger`) on the `Run` method for a function named `HttpExample`. This function writes to a storage queue that the `Queue` and `StorageAccount` attributes define on the `msg` parameter:

For more information, see the [C# guide for in-process models](<../../04_Languages_and_Development/functions_dotnet_class_library/03_Methods_recognized_as_functions.md#methods-recognized-as-functions>).

---

Legacy C# script functions use a `function.json` definition file. For more information, see the [Azure Functions C# script (.csx) developer reference](<../../04_Languages_and_Development/functions_reference_csharp/_index.md>).

For Java functions, you configure triggers and bindings by annotating specific methods and parameters. You define this HTTP trigger (`@HttpTrigger`) on the `run` method for a function named `HttpExample`. The function writes to a storage queue named `outqueue` that the `@QueueOutput` annotation defines on the `msg` parameter:

For more information, see the [Java developer guide](<../../04_Languages_and_Development/functions_reference_java/03_Triggers_and_annotations.md#triggers-and-annotations>).

The way that you define triggers and bindings for Node.js functions depends on the specific version of Node.js for Azure Functions:

**v4**

In Node.js for Azure Functions version 4, you configure triggers and bindings by using objects exported from the `@azure/functions` module. For more information, see the [Node.js developer guide](<../../04_Languages_and_Development/functions_reference_node/_index.md>).

**v3**

In Node.js for Azure Functions version 3, you configure triggers and bindings in a function-specific `function.json` file in the same folder as your code. For more information, see the [Node.js developer guide](<../../04_Languages_and_Development/functions_reference_node/_index.md>).

---

**v4**

The exported `app` object's `http` method defines an HTTP trigger. The `storageQueue` method on `output` defines an output binding on this trigger.

**v3**

This example `function.json` file defines the HTTP trigger function that returns an HTTP response and writes to a storage queue:

```json
{
  "bindings": [
    {
      "type": "httpTrigger",
      "direction": "in",
      "authLevel": "function",
      "name": "input"
    },
    {
      "type": "http",
      "direction": "out",
      "name": "$return"
    },
    {
      "type": "queue",
      "direction": "out",
      "name": "myQueueItem",
      "queueName": "outqueue",
      "connection": "MyStorageConnectionAppSetting"
    }
  ]
}
```

---

**v4**

The exported `app` object's `http` method defines an HTTP trigger. The `storageQueue` method on `output` defines an output binding on this trigger.

**v3**

This example `function.json` file defines the HTTP trigger function that returns an HTTP response and writes to a storage queue:

```json
{
  "bindings": [
    {
      "type": "httpTrigger",
      "direction": "in",
      "authLevel": "function",
      "name": "input"
    },
    {
      "type": "http",
      "direction": "out",
      "name": "$return"
    },
    {
      "type": "queue",
      "direction": "out",
      "name": "myQueueItem",
      "queueName": "outqueue",
      "connection": "MyStorageConnectionAppSetting"
    }
  ]
}
```

This example `function.json` file defines the function:

For more information, see the [PowerShell developer guide](<../../04_Languages_and_Development/functions_reference_powershell/03_Bindings.md#bindings>).

The way that you define the function depends on the version of Python for Azure Functions:

**v2**

In Python for Azure Functions version 2, you define the function directly in code by using decorators:

**v1**

In Python for Azure Functions version 1, this example `function.json` file defines an HTTP trigger function that returns an HTTP response and writes to a storage queue:

---

## Binding considerations

- Not all services support both input and output bindings. See your specific binding extension for [specific code examples for bindings](#code-examples-for-bindings).

- Triggers and bindings are defined differently depending on the development language. Make sure to select your language at the [top](#top) of this article.

- Trigger and binding names are limited to alphanumeric characters and `_`, the underscore.

## Task to add bindings to a function

You can connect your function to other services by using input or output bindings. Add a binding by adding its specific definitions to your function. To learn how, see [Add bindings to an existing function in Azure Functions](<../../04_Languages_and_Development/add_bindings_existing_function/_index.md>).

Azure Functions supports multiple bindings, which you must configure correctly. For example, a function can read data from a queue (input binding) and write data to a database (output binding) at the same time.
