---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_documentdb"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-documentdb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure DocumentDB bindings for Azure Functions

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-documentdb)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Azure DocumentDB bindings including triggers, input, and output bindings in Azure Functions. Get started with code examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-documentdb](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-documentdb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> The Azure DocumentDB extension is currently in preview. At this time, only .NET apps that use the [legacy in-process model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library) are supported.

The Azure DocumentDB bindings for Azure Functions enable you to integrate your serverless applications with Azure DocumentDB collections. The [Azure DocumentDB](https://learn.microsoft.com/en-us/azure/documentdb/overview) extension supports trigger, input, and output bindings for Azure DocumentDB.

Using the Azure DocumentDB extension, you can build functions that can:

| Action | Trigger/binding type |
| --- | --- |
| Execute on changes to a collection | [Azure DocumentDB trigger](<functions_bindings_documentdb_trigger.md>) |
| Write documents to the database | [Azure DocumentDB output binding](<functions_bindings_documentdb_output.md>)| 
| Query the database | [Azure DocumentDB input binding](<functions_bindings_documentdb_input.md>) |

Here are things you should consider when using the Azure DocumentDB extension:

- Only [.NET/C# apps that use the legacy in-process model](<../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) are currently supported in preview.

- The Azure DocumentDB binding extension doesn't currently support Microsoft Entra ID authentication and managed identities. 

- Your app must be using version `4.x` of the Azure Functions runtime.

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

## Install the extension 

Add the extension to your .NET project for an in-process app by installing [the `Microsoft.Azure.WebJobs.Extensions.AzureCosmosDb.Mongo` preview NuGet package](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.AzureCosmosDb.Mongo).

> **Important**
> While this extension has `AzureCosmosDb` in the name, the specified extension is the correct one for integrating with Azure DocumentDB.

> **Warning**
> Don't try to install this package in a .NET isolated worker process app. Errors occur and the app project can't build. To learn how to create a .NET app that uses the legacy in-process model, see [Develop legacy C# class library functions using Azure Functions](<../04_Languages_and_Development/functions_dotnet_class_library/_index.md>).

## Related articles
 
- [What is Azure DocumentDB?](https://learn.microsoft.com/en-us/azure/documentdb/overview)
- [Azure DocumentDB trigger for Azure Functions](<functions_bindings_documentdb_trigger.md>)
- [Azure DocumentDB input binding for Azure Functions](<functions_bindings_documentdb_input.md>)
- [Azure DocumentDB output binding for Azure Functions](<functions_bindings_documentdb_output.md>)
