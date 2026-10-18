---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB trigger and bindings for Azure Functions overview

**Learn page, split into 6 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand how to use Azure Cosmos DB triggers and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This set of articles explains how to work with [Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/serverless-computing-database) bindings in Azure Functions. Azure Functions supports trigger, input, and output bindings for Azure Cosmos DB. For an end-to-end scenario that uses the Azure Cosmos DB extension, see [Quickstart: Respond to database changes in Azure Cosmos DB using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_database_changes_azure_cosmosdb/_index.md>).

| Action | Type |
| --------- | --------- |
| Run a function when an Azure Cosmos DB document is created or modified | [Trigger](<../functions_bindings_cosmosdb_v2_trigger/_index.md>) |
| Read an Azure Cosmos DB document | [Input binding](<../functions_bindings_cosmosdb_v2_input/_index.md>) |
| Save changes to an Azure Cosmos DB document  |[Output binding](<../functions_bindings_cosmosdb_v2_output/_index.md>) |

> **Important**
> This version of the Azure Cosmos DB binding extension supports [Azure Functions version 4.x](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>). If your app still uses version 1.x of the Functions runtime, instead see [Azure Cosmos DB bindings for Azure Functions 1.x](<../functions_bindings_cosmosdb/_index.md>).

## Sections (read in order)

1. [Supported APIs](<01_Supported_APIs.md>)
2. [Install extension](<02_Install_extension.md>)
3. [Install bundle](<03_Install_bundle.md>)
4. [Binding types](<04_Binding_types.md>)
5. [SDK Binding Types](<05_SDK_Binding_Types.md>)
6. [host.json settings](<06_host_json_settings.md>)
