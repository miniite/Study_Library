---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_output"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB output binding for Azure Functions 2.x and higher

**Learn page, split into 13 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to use the Azure Cosmos DB output binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Cosmos DB output binding lets you write a new document to an Azure Cosmos DB database using the SQL API.

For information on setup and configuration details, see the [overview](<../functions_bindings_cosmosdb_v2/_index.md>).

> **Important**
> This article uses tabs to support multiple versions of the Node.js programming model. The v4 model is generally available and is designed to have a more flexible and intuitive experience for JavaScript and TypeScript developers. For more details about how the v4 model works, refer to the [Azure Functions Node.js developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node). To learn more about the differences between v3 and v4, refer to the [migration guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-node-upgrade-v4).
Azure Functions supports two programming models for Python. The way that you define your bindings depends on your chosen programming model.

**v2**
The Python v2 programming model lets you define bindings using decorators directly in your Python function code. For more information, see the [Python developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python#programming-model).

**v1**
The Python v1 programming model requires you to define bindings in a separate *function.json* file in the function folder. For more information, see the [Python developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python#programming-model).

---

This article supports both programming models.

A C# function can be created by using one of the following C# modes:

* [Isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide): Compiled C# function that runs in a worker process that's isolated from the runtime. Isolated worker process is required to support C# functions running on LTS and non-LTS versions .NET and the .NET Framework. Extensions for isolated worker process functions use `Microsoft.Azure.Functions.Worker.Extensions.*` namespaces.
* [In-process model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library): Compiled C# function that runs in the same process as the Functions runtime. In a variation of this model, Functions can be run using [C# scripting](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-csharp), which is supported primarily for C# portal editing. Extensions for in-process functions use `Microsoft.Azure.WebJobs.Extensions.*` namespaces.

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

## Sections (read in order)

1. [Example](<01_Example.md>)
2. [Example - Queue trigger, write one doc](<02_Example_Queue_trigger_write_one_do.md>)
3. [Example - Queue trigger, write one doc (v4 extension)](<03_Example_Queue_trigger_write_one_do.md>)
4. [Example - Queue trigger, write docs using IAsyncCollector](<04_Example_Queue_trigger_write_docs_u.md>)
5. [Example - Queue trigger, save message to database via return value](<05_Example_Queue_trigger_save_message.md>)
6. [Example - HTTP trigger, save one document to database via OutputBinding](<06_Example_HTTP_trigger_save_one_docu.md>)
7. [Example - HTTP trigger, save multiple documents to database via OutputBinding](<07_Example_HTTP_trigger_save_multiple.md>)
8. [Attributes](<08_Attributes.md>)
9. [Decorators](<09_Decorators.md>)
10. [Annotations](<10_Annotations.md>)
11. [Configuration](<11_Configuration.md>)
12. [Usage](<12_Usage.md>)
13. [Connections](<13_Connections.md>)
