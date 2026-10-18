---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_expressions_patterns/03_Trigger_metadata"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-expressions-patterns"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions binding expressions and patterns - Trigger metadata

[← Trigger file name](<02_Trigger_file_name.md>) · [JSON payloads →](<04_JSON_payloads.md>) · section 3/4 of [Azure Functions binding expressions and patterns](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to create various Azure Functions binding expressions based on common patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-expressions-patterns](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-expressions-patterns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In addition to the data payload that a trigger provides (such as the content of the queue message that triggered a function), many triggers provide other metadata values. You can use these values as input parameters in C# and F# or as properties on the `context.bindings` object in JavaScript.

For example, an Azure Queue Storage trigger supports the following properties:

* `QueueTrigger` (triggering message content if the string is valid)
* `DequeueCount`
* `ExpirationTime`
* `Id`
* `InsertionTime`
* `NextVisibleTime`
* `PopReceipt`

These metadata values are accessible in the `function.json` file properties. For example, suppose you use a queue trigger and the queue message contains the name of a blob that you want to read. In the `function.json` file, you can use the `queueTrigger` metadata property in the blob `path` property, as shown in the following example:

```json
{
  "bindings": [
    {
      "name": "myQueueItem",
      "type": "queueTrigger",
      "queueName": "myqueue-items",
      "connection": "MyStorageConnection",
    },
    {
      "name": "myInputBlob",
      "type": "blob",
      "path": "samples-workitems/{queueTrigger}",
      "direction": "in",
      "connection": "MyStorageConnection"
    }
  ]
}
```

You can find details of metadata properties for each trigger in the corresponding reference article. For an example, see the [metadata for an Azure Queue Storage trigger](<../functions_bindings_storage_queue_trigger/_index.md>). Documentation is also available on the **Integrate** tab of the portal, in the **Documentation** section below the binding configuration area.
