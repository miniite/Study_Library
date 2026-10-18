---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_scenarios/07_Respond_to_database_changes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions scenarios - Respond to database changes

[← Build a serverless workflow](<06_Build_a_serverless_workflow.md>) · [Create reliable message systems →](<08_Create_reliable_message_systems.md>) · section 7/8 of [Azure Functions scenarios](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Identify common scenarios that use Azure Functions to provide serverless compute resources in an Azure cloud-based architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some processes need to log, audit, or perform other operations when stored data changes. Functions triggers provide a good way to get notified of data changes to initial such an operation.

![Diagram of a function being used to respond to database changes.](<../../_media/respond_to_database_changes_6eb4cb.png>)

Consider these examples:

+ [Quickstart: Respond to database changes in Azure Cosmos DB using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_database_changes_azure_cosmosdb/_index.md>)

+ [Quickstart: Respond to database changes in Azure SQL Database using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_database_changes_azure_sqldb/_index.md>)
+ [Sample: Azure Functions with Azure Cosmos DB (trigger)](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-cosmosdb)

+ [Sample: Azure Functions with Azure SQL Database (trigger)](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-sql)
+ [Sample: Azure Functions with Azure Cosmos DB Trigger](https://github.com/Azure-Samples/functions-quickstart-java-azd-cosmosdb)
+ [Sample: Azure Functions with Azure Cosmos DB Trigger](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-cosmosdb)
+ [Sample: Azure Functions with Azure Cosmos DB Trigger](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-cosmosdb)
+ [Sample: Azure Functions with Azure Cosmos DB Trigger](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-cosmosdb)

+ [Sample: Azure Functions with Azure SQL Database (trigger)](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-sql)
+ [Sample: Azure Functions with Azure Cosmos DB Trigger](https://github.com/Azure-Samples/functions-quickstart-python-azd-cosmosdb)

+ [Sample: Azure Functions with Azure SQL Database (trigger)](https://github.com/Azure-Samples/functions-quickstart-python-azd-sql)
