---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_input"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB input binding for Azure Functions 2.x and higher

**Learn page, split into 37 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to use the Azure Cosmos DB input binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Cosmos DB input binding uses the SQL API to retrieve one or more Azure Cosmos DB documents and passes them to the input parameter of the function. The document ID or query parameters can be determined based on the trigger that invokes the function.

For information on setup and configuration details, see the [overview](<../functions_bindings_cosmosdb_v2/_index.md>).

> **Note**
> When the collection is [partitioned](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning-overview#logical-partitions), lookup operations must also specify the partition key value.
>

> **Important**
> This article uses tabs to support multiple versions of the Node.js programming model. The v4 model is generally available and is designed to have a more flexible and intuitive experience for JavaScript and TypeScript developers. For more details about how the v4 model works, refer to the [Azure Functions Node.js developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node). To learn more about the differences between v3 and v4, refer to the [migration guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-node-upgrade-v4).
Azure Functions supports two programming models for Python. The way that you define your bindings depends on your chosen programming model.

**v2**
The Python v2 programming model lets you define bindings using decorators directly in your Python function code. For more information, see the [Python developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python#programming-model).

**v1**
The Python v1 programming model requires you to define bindings in a separate *function.json* file in the function folder. For more information, see the [Python developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python#programming-model).

---

This article supports both programming models.

## Sections (read in order)

1. [Example](<01_Example.md>)
2. [Example - Queue trigger, look up ID from JSON](<02_Example_Queue_trigger_look_up_ID_f.md>)
3. [Example - Queue trigger, look up ID from JSON](<03_Example_Queue_trigger_look_up_ID_f.md>)
4. [Example - HTTP trigger, look up ID from query string](<04_Example_HTTP_trigger_look_up_ID_fr.md>)
5. [Example - HTTP trigger, look up ID from route data](<05_Example_HTTP_trigger_look_up_ID_fr.md>)
6. [Example - HTTP trigger, look up ID from route data, using SqlQuery](<06_Example_HTTP_trigger_look_up_ID_fr.md>)
7. [Example - HTTP trigger, get multiple docs, using SqlQuery](<07_Example_HTTP_trigger_get_multiple.md>)
8. [Example - HTTP trigger, get multiple docs, using DocumentClient](<08_Example_HTTP_trigger_get_multiple.md>)
9. [Example - HTTP trigger, get multiple docs, using CosmosClient](<09_Example_HTTP_trigger_get_multiple.md>)
10. [Example - HTTP trigger, look up ID from query string - String parameter](<10_Example_HTTP_trigger_look_up_ID_fr.md>)
11. [Example - HTTP trigger, look up ID from query string - POJO parameter](<11_Example_HTTP_trigger_look_up_ID_fr.md>)
12. [Example - HTTP trigger, look up ID from route data](<12_Example_HTTP_trigger_look_up_ID_fr.md>)
13. [Example - HTTP trigger, look up ID from route data, using SqlQuery](<13_Example_HTTP_trigger_look_up_ID_fr.md>)
14. [Example - HTTP trigger, get multiple docs from route data, using SqlQuery](<14_Example_HTTP_trigger_get_multiple.md>)
15. [Example - Queue trigger, look up ID from JSON](<15_Example_Queue_trigger_look_up_ID_f.md>)
16. [Example - HTTP trigger, look up ID from query string](<16_Example_HTTP_trigger_look_up_ID_fr.md>)
17. [Example - HTTP trigger, look up ID from route data](<17_Example_HTTP_trigger_look_up_ID_fr.md>)
18. [Example - Queue trigger, get multiple docs, using SqlQuery](<18_Example_Queue_trigger_get_multiple.md>)
19. [Example - Queue trigger, look up ID from JSON](<19_Example_Queue_trigger_look_up_ID_f.md>)
20. [Example - HTTP trigger, look up ID from query string](<20_Example_HTTP_trigger_look_up_ID_fr.md>)
21. [Example - HTTP trigger, look up ID from route data](<21_Example_HTTP_trigger_look_up_ID_fr.md>)
22. [Example - Queue trigger, get multiple docs, using SqlQuery](<22_Example_Queue_trigger_get_multiple.md>)
23. [Example - Queue trigger, look up ID from JSON](<23_Example_Queue_trigger_look_up_ID_f.md>)
24. [Example - HTTP trigger, look up ID from query string](<24_Example_HTTP_trigger_look_up_ID_fr.md>)
25. [Example - HTTP trigger, look up ID from route data](<25_Example_HTTP_trigger_look_up_ID_fr.md>)
26. [Example - Queue trigger, get multiple docs, using SqlQuery](<26_Example_Queue_trigger_get_multiple.md>)
27. [Example - Using SDK-Type Bindings for Cosmos DB (Preview)](<27_Example_Using_SDK_Type_Bindings_fo.md>)
28. [Example - Queue trigger, look up ID from JSON](<28_Example_Queue_trigger_look_up_ID_f.md>)
29. [Example - HTTP trigger, look up ID from query string](<29_Example_HTTP_trigger_look_up_ID_fr.md>)
30. [Example - HTTP trigger, look up ID from route data](<30_Example_HTTP_trigger_look_up_ID_fr.md>)
31. [Example - Queue trigger, get multiple docs, using SqlQuery](<31_Example_Queue_trigger_get_multiple.md>)
32. [Attributes](<32_Attributes.md>)
33. [Decorators](<33_Decorators.md>)
34. [Annotations](<34_Annotations.md>)
35. [Configuration](<35_Configuration.md>)
36. [Usage](<36_Usage.md>)
37. [Connections](<37_Connections.md>)
