---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_dotnet_to_isolated_model/06_Migrate_your_local_project_Functio"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate C# apps from the in-process model to the isolated worker model - Migrate your local project - Function signature changes

[← Migrate your local project - Program.cs file](<05_Migrate_your_local_project_Program.md>) · [Migrate your local project - local.settings.json file →](<07_Migrate_your_local_project_local_s.md>) · section 6/11 of [Migrate C# apps from the in-process model to the isolated worker model](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Learn how to migrate your existing C# function apps running on .NET in the in-process model to the isolated worker model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some key types change between the in-process model and the isolated worker model. Many of these changes relate to the attributes, parameters, and return types that make up the function signature. For each of your functions, make changes to:

- The function attribute, which also sets the function's name
- How the function obtains an `ILogger`/`ILogger<T>`
- Trigger and binding attributes and parameters

The rest of this section walks you through each of these steps.

#### Function attributes

The `Function` attribute in the isolated worker model replaces the `FunctionName` attribute. The new attribute has the same signature, and the only difference is in the name. You can therefore perform a string replacement across your project.

#### Logging

In the in-process model, you could include an optional `ILogger` parameter for your function, or you could use dependency injection to get an `ILogger<T>`. If your app already used dependency injection, the same mechanisms work in the isolated worker model.

However, for any Functions that relied on the `ILogger` method parameter, you need to make a change. Use dependency injection to obtain an `ILogger<T>`. Use the following steps to migrate the function's logging mechanism:

1. In your function class, add a `private readonly ILogger<MyFunction> _logger;` property, replacing `MyFunction` with the name of your function class.

1. Create a constructor for your function class that takes in the `ILogger<T>` as a parameter:

    ```csharp
    public MyFunction(ILogger<MyFunction> logger) {
        _logger = logger;
    }
    ```

    Replace both instances of `MyFunction` in the preceding code snippet with the name of your function class.

1. For logging operations in your function code, replace references to the `ILogger` parameter with `_logger`.

1. Remove the `ILogger` parameter from your function signature.

To learn more, see [Logging in the isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/15_Logging.md#logging>).

#### Trigger and binding changes

When you [changed your package references in a previous step](#package-references), you introduced errors for your triggers and bindings that you can now fix:

1. Remove any `using Microsoft.Azure.WebJobs;` statements.

1. Add a `using Microsoft.Azure.Functions.Worker;` statement.

1. For each binding attribute, change the attribute's name as specified in its reference documentation, which you can find in the [Supported bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/02_Supported_bindings.md#supported-bindings>) index. In general, the attribute names change as follows:

    - **Triggers typically remain named the same way.** For example, `QueueTrigger` is the attribute name for both models.
    - **Input bindings typically need `Input` added to their name.** For example, if you used the `CosmosDB` input binding attribute in the in-process model, the attribute would now be `CosmosDBInput`.
    - **Output bindings typically need `Output` added to their name.** For example, if you used the `Queue` output binding attribute in the in-process model, this attribute would now be `QueueOutput`.
 
1. Update the attribute parameters to reflect the isolated worker model version, as specified in the binding's reference documentation. 

    For example, in the in-process model, a blob output binding is represented by a `[Blob(...)]` attribute that includes an `Access` property. In the isolated worker model, the blob output attribute would be `[BlobOutput(...)]`. The binding no longer requires the `Access` property, so you can remove that parameter. So `[Blob("sample-images-sm/{fileName}", FileAccess.Write, Connection = "MyStorageConnection")]` becomes `[BlobOutput("sample-images-sm/{fileName}", Connection = "MyStorageConnection")]`.

1. Move output bindings out of the function parameter list. If you have just one output binding, you can apply this binding to the return type of the function. If you have multiple outputs, create a new class with properties for each output, and apply the attributes to those properties. To learn more, see [Multiple output bindings](<../../04_Languages_and_Development/dotnet_isolated_process_guide/13_Bindings.md#multiple-output-bindings>).

1. Consult each binding's reference documentation for the types it allows you to bind to. In some cases, you might need to change the type. For output bindings, if the in-process model version used an `IAsyncCollector<T>`, you can replace this type by binding to an array of the target type: `T[]`. You can also consider replacing the output binding with a client object for the service it represents, either as the binding type for an input binding if available, or by [injecting a client yourself](<../../04_Languages_and_Development/dotnet_isolated_process_guide/07_Start_up_and_configuration_Depende.md#register-azure-clients>).

1. If your function includes an `IBinder` parameter, remove it. Replace the functionality with a client object for the service it represents, either as the binding type for an input binding if available, or by [injecting a client yourself](<../../04_Languages_and_Development/dotnet_isolated_process_guide/07_Start_up_and_configuration_Depende.md#register-azure-clients>).

1. Update the function code to work with any new types.

#### Migrate to asynchronous HTTP stream I/O

If an HTTP-triggered function uses [ASP.NET Core integration], replace synchronous reads from and writes to HTTP request and response streams with asynchronous methods. Synchronous operations can fail with `InvalidOperationException: Synchronous operations are disallowed`. For example, replace `ReadToEnd` with `ReadToEndAsync`, `Write` with `WriteAsync`, `WriteString` with `WriteStringAsync`, and `Flush` with `FlushAsync`.

When you await these operations, mark the function method as `async` and wrap its return type in `Task<T>`. For example, change `IActionResult` to `Task<IActionResult>` or `MultiResponse` to `Task<MultiResponse>`. ASP.NET Core disallows synchronous request and response I/O by default because synchronous I/O can cause thread pool starvation. If a dependency or serializer doesn't support asynchronous I/O, see [JSON serialization with ASP.NET Core integration](<../../04_Languages_and_Development/dotnet_isolated_process_guide/14_HTTP_trigger.md#json-serialization-with-aspnet-core-integration>) for instructions to enable synchronous I/O (`AllowSynchronousIO`) as a compatibility option.
