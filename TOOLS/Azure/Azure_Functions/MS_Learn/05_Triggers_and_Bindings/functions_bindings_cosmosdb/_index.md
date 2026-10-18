---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB bindings for Azure Functions 1.x

**Learn page, split into 21 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand how to use Azure Cosmos DB triggers and bindings in Azure Functions 1.x.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> [!div class="op_single_selector" title1="Select the version of the Azure Functions runtime you are using: "]
> * [Version 1](<_index.md>)
> * [Version 2](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2)

> **Important**
> [Support ended for version 1.x of the Azure Functions runtime on September 14, 2026](https://aka.ms/azure-functions-retirements/hostv1). [Migrate your apps to version 4.x](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4) for full support.

This article explains how to work with [Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/serverless-computing-database) bindings in Azure Functions. Azure Functions supports trigger, input, and output bindings for Azure Cosmos DB.

Keep these important considerations in mind when using the Azure Cosmos DB binding for the Functions v1.x runtime:

* This article is for Azure Functions 1.x. We recommend that you run your functions on the most recent version of the Functions runtime. For information about how to use these bindings in the latest Functions runtime, see [Azure Cosmos DB bindings for Azure Functions 2.x](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2).

* This binding was originally named DocumentDB. In Azure Functions version 1.x, only the trigger was renamed Azure Cosmos DB; the input binding, output binding, and NuGet package retain the DocumentDB name.

* Azure Cosmos DB bindings are only supported for use with the SQL API. For all other Azure Cosmos DB APIs, you should access the database from your function by using the static client for your API, including [Azure DocumentDB](https://learn.microsoft.com/en-us/azure/documentdb/),[Azure Cosmos DB for MongoDB](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb-introduction), [Azure Cosmos DB for Apache Cassandra](https://learn.microsoft.com/en-us/azure/cosmos-db/cassandra-introduction), [Azure Cosmos DB for Apache Gremlin](https://learn.microsoft.com/en-us/azure/cosmos-db/graph-introduction), and [Azure Cosmos DB for Table](https://learn.microsoft.com/en-us/azure/cosmos-db/table-introduction).

* The Azure Cosmos DB bindings for the Functions v1.x runtime don't support Microsoft Entra authentication and managed identities. To improve security, you should upgrade to run on the latest version of the Functions runtime.

## Sections (read in order)

1. [Packages - Functions 1.x](<01_Packages_Functions_1_x.md>)
2. [Trigger - example](<02_Trigger_example.md>)
3. [Trigger - attributes](<03_Trigger_attributes.md>)
4. [Trigger - configuration](<04_Trigger_configuration.md>)
5. [Trigger - usage](<05_Trigger_usage.md>)
6. [Input - example](<06_Input_example.md>)
7. [Input - example - Queue trigger, look up ID from JSON](<07_Input_example_Queue_trigger_look_u.md>)
8. [Input - example - HTTP trigger, look up ID from query string](<08_Input_example_HTTP_trigger_look_up.md>)
9. [Input - example - HTTP trigger, look up ID from route data](<09_Input_example_HTTP_trigger_look_up.md>)
10. [Input - example - HTTP trigger, look up ID from route data, using SqlQuery](<10_Input_example_HTTP_trigger_look_up.md>)
11. [Input - example - HTTP trigger, get multiple docs, using SqlQuery](<11_Input_example_HTTP_trigger_get_mul.md>)
12. [Input - example - HTTP trigger, get multiple docs, using DocumentClient (C#)](<12_Input_example_HTTP_trigger_get_mul.md>)
13. [Input - example - Queue trigger, look up ID from JSON](<13_Input_example_Queue_trigger_look_u.md>)
14. [Input - example - HTTP trigger, look up ID from query string](<14_Input_example_HTTP_trigger_look_up.md>)
15. [Input - example - HTTP trigger, look up ID from route data](<15_Input_example_HTTP_trigger_look_up.md>)
16. [Input - example - Queue trigger, get multiple docs, using SqlQuery](<16_Input_example_Queue_trigger_get_mu.md>)
17. [Input - attributes](<17_Input_attributes.md>)
18. [Input - configuration](<18_Input_configuration.md>)
19. [Output - example](<19_Output_example.md>)
20. [Output - attributes](<20_Output_attributes.md>)
21. [Output - configuration](<21_Output_configuration.md>)
