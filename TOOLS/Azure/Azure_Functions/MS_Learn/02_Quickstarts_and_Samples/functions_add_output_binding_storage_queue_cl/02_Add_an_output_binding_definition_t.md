---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_storage_queue_cl/02_Add_an_output_binding_definition_t"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Functions to Azure Storage using command line tools - Add an output binding definition to the function

[← Configure your local environment](<01_Configure_your_local_environment.md>) · [Add code to use the output binding →](<03_Add_code_to_use_the_output_binding.md>) · section 2/7 of [Connect Azure Functions to Azure Storage using command line tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to connect Azure Functions to an Azure Storage queue by adding an output binding to your command line project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Although a function can have only one trigger, it can have multiple input and output bindings, which lets you connect to other Azure services and resources without writing custom integration code.

When using the [Node.js v4 programming model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node), binding attributes are defined directly in the *./src/functions/HttpExample.js* file. From the previous quickstart, your file already contains an HTTP binding defined by the `app.http` method. 

When using the [Node.js v4 programming model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node), binding attributes are defined directly in the *./src/functions/HttpExample.js* file. From the previous quickstart, your file already contains an HTTP binding defined by the `app.http` method. 

You declare these bindings in the *function.json* file in your function folder. From the previous quickstart, your *function.json* file in the *HttpExample* folder contains two bindings in the `bindings` collection:  
When using the [Python v2 programming model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python), binding attributes are defined directly in the *function_app.py* file as decorators. From the previous quickstart, your *function_app.py* file already contains one decorator-based binding:

```python
import azure.functions as func
import logging

app = func.FunctionApp()

@app.function_name(name="HttpTrigger1")
@app.route(route="hello", auth_level=func.AuthLevel.ANONYMOUS)
```

The `route` decorator adds HttpTrigger and HttpOutput binding to the function, which enables your function be triggered when http requests hit the specified route. 

To write to an Azure Storage queue from this function, add the `queue_output` decorator to your function code:

```python
@app.queue_output(arg_name="msg", queue_name="outqueue", connection="AzureWebJobsStorage")
```

In the decorator, `arg_name` identifies the binding parameter referenced in your code, `queue_name` is name of the queue that the binding writes to, and `connection` is the name of an application setting that contains the connection string for the Storage account. In quickstarts you use the same storage account as the function app, which is in the `AzureWebJobsStorage` setting (from *local.settings.json* file). When the `queue_name` doesn't exist, the binding creates it on first use.
 

To write to an Azure Storage queue:

* Add an `extraOutputs` property to the binding configuration

    ```typescript
    {
        methods: ['GET', 'POST'],
        extraOutputs: [sendToQueue], // add output binding to HTTP trigger
        authLevel: 'anonymous',
        handler: () => {}
    }
    ```

* Add a `output.storageQueue` function above the `app.http` call

    :::code language="typescript" source="~/functions-docs-javascript/functions-add-output-binding-storage-queue-cli-v4-programming-model-ts/src/functions/httpTrigger1.ts" range="10-13":::

The second binding in the collection is named `res`. This `http` binding is an output binding (`out`) that is used to write the HTTP response.

To write to an Azure Storage queue from this function, add an `out` binding of type `queue` with the name `msg`, as shown in the code below:

For a `queue` type, you must specify the name of the queue in `queueName` and provide the *name* of the Azure Storage connection (from *local.settings.json* file) in `connection`.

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
In a Java project, the bindings are defined as binding annotations on the function method. The *function.json* file is then autogenerated based on these annotations.

Browse to the location of your function code under _src/main/java_, open the *Function.java* project file, and add the following parameter to the `run` method definition:

```java
@QueueOutput(name = "msg", queueName = "outqueue", connection = "AzureWebJobsStorage") OutputBinding<String> msg
```

The `msg` parameter is an [`OutputBinding<T>`](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.outputbinding) type, which represents a collection of strings. These strings are written as messages to an output binding when the function completes. In this case, the output is a storage queue named `outqueue`. The connection string for the Storage account is set by the `connection` method. You pass the application setting that contains the Storage account connection string, rather than passing the connection string itself.

The `run` method definition must now look like the following example:  

```java
@FunctionName("HttpTrigger-Java")
public HttpResponseMessage run(
        @HttpTrigger(name = "req", methods = {HttpMethod.GET, HttpMethod.POST}, authLevel = AuthorizationLevel.FUNCTION)  
        HttpRequestMessage<Optional<String>> request, 
        @QueueOutput(name = "msg", queueName = "outqueue", connection = "AzureWebJobsStorage") 
        OutputBinding<String> msg, final ExecutionContext context) {
    ...
}
```

## Install the Azure Queue Storage SDK

From the root of your project, run the following command to install the current major version of the Azure Queue Storage SDK for Go:

```console
go get github.com/Azure/azure-sdk-for-go/sdk/storage/azqueue
```

For more information on the details of bindings, see [Azure Functions triggers and bindings concepts](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>) and [queue output configuration](<../../05_Triggers_and_Bindings/functions_bindings_storage_queue_output/04_Configuration.md#configuration>).
