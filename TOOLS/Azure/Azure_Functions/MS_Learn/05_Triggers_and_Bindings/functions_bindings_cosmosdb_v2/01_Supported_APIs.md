---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2/01_Supported_APIs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB trigger and bindings for Azure Functions overview - Supported APIs

[← overview](<_index.md>) · [Install extension →](<02_Install_extension.md>) · section 1/6 of [Azure Cosmos DB trigger and bindings for Azure Functions overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Understand how to use Azure Cosmos DB triggers and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This table indicates how to connect to the various Azure Cosmos DB APIs from your function code:

| API | Recommendation |
| ---- | ---- |
| [Azure Cosmos DB for NoSQL](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/) | Use the [Azure Cosmos DB binding extension](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2) |
| [Azure DocumentDB](https://learn.microsoft.com/en-us/azure/documentdb/) | [Use a native client SDK](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/how-to-dotnet-get-started).|
| [Azure Cosmos DB for MongoDB](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/) | [Use a native client SDK](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/how-to-dotnet-get-started).|
| [Azure Cosmos DB for Table](https://learn.microsoft.com/en-us/azure/cosmos-db/table/) | Use version 5.x or later of the [Azure Tables binding extension](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table).| 
| [Azure Cosmos DB for Apache Cassandra](https://learn.microsoft.com/en-us/azure/cosmos-db/cassandra) | [Use a native client SDK](https://learn.microsoft.com/en-us/azure/cosmos-db/postgresql/howto-connect). |
| [Azure Cosmos DB for Apache Gremlin (Graph API)](https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/) | [Use a native client SDK](https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/support#compatible-client-libraries)|
| [Azure Cosmos DB for PostgreSQL](https://learn.microsoft.com/en-us/azure/cosmos-db/postgresql/) | [Use a native client SDK](https://learn.microsoft.com/en-us/azure/cosmos-db/postgresql/howto-connect). |
