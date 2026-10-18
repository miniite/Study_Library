---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_hub_cosmos_db"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-hub-cosmos-db"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create a function in Java with an Event Hub trigger and an Azure Cosmos DB output binding

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-hub-cosmos-db)

<!-- explainer:start -->
> **From Microsoft Learn** - This tutorial shows you how to consume events from Event Hubs to make updates in Azure Cosmos DB using a function written in Java.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-hub-cosmos-db](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-hub-cosmos-db); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial shows you how to use Azure Functions to create a Java function that analyzes a continuous stream of temperature and pressure data. Event hub events that represent sensor readings trigger the function. The function processes the event data, then adds status entries to an Azure Cosmos DB instance.

In this tutorial, you'll:

> [!div class="checklist"]
> * Create and configure Azure resources using the Azure CLI.
> * Create and test Java functions that interact with these resources.
> * Deploy your functions to Azure and monitor them with Application Insights.

## Sections (read in order)

1. [Prerequisites + Create Azure resources](<01_Prerequisites_Create_Azure_resourc.md>)
2. [Configure your function app](<02_Configure_your_function_app.md>)
3. [Create and test your functions](<03_Create_and_test_your_functions.md>)
4. [Deploy to Azure and view app telemetry](<04_Deploy_to_Azure_and_view_app_telem.md>)
5. [Next steps](<05_Next_steps.md>)
