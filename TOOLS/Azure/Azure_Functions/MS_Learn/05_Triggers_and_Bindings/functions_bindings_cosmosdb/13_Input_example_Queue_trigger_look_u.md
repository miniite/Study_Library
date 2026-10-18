---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb/13_Input_example_Queue_trigger_look_u"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB bindings for Azure Functions 1.x - Input - example - Queue trigger, look up ID from JSON

[← Input - example - HTTP trigger, get multiple docs, using DocumentClient (C#)](<12_Input_example_HTTP_trigger_get_mul.md>) · [Input - example - HTTP trigger, look up ID from query string →](<14_Input_example_HTTP_trigger_look_up.md>) · section 13/21 of [Azure Cosmos DB bindings for Azure Functions 1.x](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/21)** - Understand how to use Azure Cosmos DB triggers and bindings in Azure Functions 1.x.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example shows an Azure Cosmos DB input binding in a *function.json* file and a [JavaScript function](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node) that uses the binding. The function reads a single document and updates the document's text value.

Here's the binding data in the *function.json* file:

```json
{
    "name": "inputDocumentIn",
    "type": "documentDB",
    "databaseName": "MyDatabase",
    "collectionName": "MyCollection",
    "id" : "{queueTrigger_payload_property}",
    "partitionKey": "{queueTrigger_payload_property}",
    "connection": "MyAccount_COSMOSDB",
    "direction": "in"
},
{
    "name": "inputDocumentOut",
    "type": "documentDB",
    "databaseName": "MyDatabase",
    "collectionName": "MyCollection",
    "createIfNotExists": false,
    "partitionKey": "{queueTrigger_payload_property}",
    "connection": "MyAccount_COSMOSDB",
    "direction": "out"
}
```

The [configuration](#input---configuration) section explains these properties.

Here's the JavaScript code:

```javascript
    // Change input document contents using Azure Cosmos DB input binding, using context.bindings.inputDocumentOut
    module.exports = async function (context) {
        context.bindings.inputDocumentOut = context.bindings.inputDocumentIn;
        context.bindings.inputDocumentOut.text = "This was updated!";
    };
```

<a id="http-trigger-look-up-id-from-query-string-javascript"></a>
