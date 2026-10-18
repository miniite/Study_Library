---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_queue_output/04_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Queue storage output bindings for Azure Functions - Configuration

[← Annotations](<03_Annotations.md>) · [Usage →](<05_Usage.md>) · section 4/6 of [Azure Queue storage output bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn to create Azure Queue storage messages in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_Applies only to the Python v1 programming model._

**Model v4**

The following table explains the properties that you can set on the `options` object passed to the `output.storageQueue()` method.

| Property | Description |
|---------|------------------------|
|**queueName** | The name of the queue. |
|**connection** | The name of an app setting or setting collection that specifies how to connect to Azure Queues. See [Connections](#connections).|

**Model v3**

The following table explains the binding configuration properties that you set in the *function.json* file.

| Property | Description |
|---------|-----------------------|
|**type** |Must be set to `queue`. This property is set automatically when you create the trigger in the Azure portal.|
|**direction** |  Must be set to `out`. This property is set automatically when you create the trigger in the Azure portal. |
|**name** |  The name of the variable that represents the queue in function code. Set to `$return` to reference the function return value.|
|**queueName** | The name of the queue. |
|**connection** | The name of an app setting or setting collection that specifies how to connect to Azure Queues. See [Connections](#connections).|

---

When you're developing locally, add your application settings in the [local.settings.json file](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local#local-settings-file) in the `Values` collection.

The following table explains the binding configuration properties that you set in the *function.json* file.

|function.json property | Description|
|---------|-----------------------|
|**type** |Must be set to `queue`. This property is set automatically when you create the trigger in the Azure portal.|
|**direction** |  Must be set to `out`. This property is set automatically when you create the trigger in the Azure portal. |
|**name** |  The name of the variable that represents the queue in function code. Set to `$return` to reference the function return value.|
|**queueName** | The name of the queue. |
|**connection** | The name of an app setting or setting collection that specifies how to connect to Azure Queues. See [Connections](#connections).|

When you're developing locally, add your application settings in the [local.settings.json file](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local#local-settings-file) in the `Values` collection.

See the [Example section](#example) for complete examples.
