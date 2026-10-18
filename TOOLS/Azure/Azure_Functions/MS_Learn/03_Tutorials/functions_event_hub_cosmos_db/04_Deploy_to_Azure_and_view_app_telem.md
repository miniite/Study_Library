---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_hub_cosmos_db/04_Deploy_to_Azure_and_view_app_telem"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-hub-cosmos-db"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create a function in Java with an Event Hub trigger and an Azure Cosmos DB output binding - Deploy to Azure and view app telemetry

[← Create and test your functions](<03_Create_and_test_your_functions.md>) · [Next steps →](<05_Next_steps.md>) · section 4/5 of [Tutorial: Create a function in Java with an Event Hub trigger and an Azure Cosmos DB output binding](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - This tutorial shows you how to consume events from Event Hubs to make updates in Azure Cosmos DB using a function written in Java.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-hub-cosmos-db](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-hub-cosmos-db); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Finally, you can deploy your app to Azure and verify that it continues to work the same way it did locally.

Deploy your project to Azure using the following command:

**Bash**

```Bash
mvn azure-functions:deploy
```

**Cmd**

```cmd
mvn azure-functions:deploy
```

---

Your functions now run in Azure, and continue to accumulate data in your Azure Cosmos DB. You can view your deployed function app in the Azure portal, and view app telemetry through the connected Application Insights resource, as shown in the following screenshots:

**Live Metrics Stream:**

![Application Insights Live Metrics Stream](<../../_media/application_insights_live_metrics_stream_66d27c.png>)

**Performance:**

![Application Insights Performance blade](<../../_media/application_insights_performance_466246.png>)

## Clean up resources

When you're finished with the Azure resources you created in this tutorial, you can delete them using the following command:

**Bash**

```azurecli-interactive
az group delete --name $RESOURCE_GROUP
```

**Cmd**

```azurecli
az group delete --name %RESOURCE_GROUP%
```

---
