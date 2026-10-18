---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2/02_Install_extension"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB trigger and bindings for Azure Functions overview - Install extension

[← Supported APIs](<01_Supported_APIs.md>) · [Install bundle →](<03_Install_bundle.md>) · section 2/6 of [Azure Cosmos DB trigger and bindings for Azure Functions overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Understand how to use Azure Cosmos DB triggers and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The extension NuGet package you install depends on the C# mode you're using in your function app: 

**Isolated worker model**

Functions execute in an isolated C# worker process. To learn more, see [Guide for running C# Azure Functions in an isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>).

**In-process model**

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

Functions execute in the same process as the Functions host. To learn more, see [Develop C# class library functions using Azure Functions](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>).

In a variation of this model, Functions can be run using [C# scripting], which is supported primarily for C# portal editing. To update existing binding extensions for C# script apps running in the portal without having to republish your function app, see [Update your extensions].

---

The process for installing the extension varies depending on the extension version:

**Extension 4.x+**

_This section describes using a [class library](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>). For [C# scripting], you would need to instead [install the extension bundle][Update your extensions], version 4.x._

This version of the Azure Cosmos DB bindings extension introduces the ability to [connect using an identity instead of a secret](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/03_Define_connections.md#define-connections>).

This version also changes the types that you can bind to, replacing the types from the v2 SDK `Microsoft.Azure.DocumentDB` with newer types from the v3 SDK [Microsoft.Azure.Cosmos](https://learn.microsoft.com/en-us/azure/cosmos-db/sql/sql-api-sdk-dotnet-standard). Learn more about how these new types are different and how to migrate to them from the [SDK migration guide](https://learn.microsoft.com/en-us/azure/cosmos-db/migrate-dotnet-v3), [trigger](<../functions_bindings_cosmosdb_v2_trigger/_index.md>), [input binding](<../functions_bindings_cosmosdb_v2_input/_index.md>), and [output binding](<../functions_bindings_cosmosdb_v2_output/_index.md>) examples.

This extension version is available as a [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.CosmosDB), version 4.x.

**Extension 3.x**

_This section describes using a [class library](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>). For [C# scripting], you would need to instead [install the extension bundle][Update your extensions], version 2.x or 3.x._

Working with the trigger and bindings requires that you reference the appropriate NuGet package. Install the [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.CosmosDB/3.0.10), version 3.x.

**Extension 4.x+**

This version of the Azure Cosmos DB bindings extension introduces the ability to [connect using an identity instead of a secret](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/03_Define_connections.md#define-connections>).

Add the extension to your project by installing the [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.CosmosDB/), version 4.x.

If you're writing your application using F#, you must also configure this extension as part of the app's [startup configuration](<../../04_Languages_and_Development/dotnet_isolated_process_guide/05_Start_up_and_configuration.md#start-up-and-configuration>). In the call to `ConfigureFunctionsWorkerDefaults()` or `ConfigureFunctionsWebApplication()`, add a delegate that takes an `IFunctionsWorkerApplication` parameter. Then within the body of that delegate, call `ConfigureCosmosDBExtension()` on the object:

```fsharp
let hostBuilder = new HostBuilder()
hostBuilder.ConfigureFunctionsWorkerDefaults(fun (context: HostBuilderContext) (appBuilder: IFunctionsWorkerApplicationBuilder) ->
    appBuilder.ConfigureCosmosDBExtension() |> ignore
) |> ignore
```

**Extension 3.x**

Add the extension to your project by installing the [NuGet package](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.CosmosDB/), version 3.x.

---
