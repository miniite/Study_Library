---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_queue_trigger/06_Metadata"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Queue storage trigger for Azure Functions - Metadata

[← Usage](<05_Usage.md>) · [Connections →](<07_Connections.md>) · section 6/10 of [Azure Queue storage trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Learn to run an Azure Function as Azure Queue storage data changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The queue trigger provides several [metadata properties](<../functions_bindings_expressions_patterns/03_Trigger_metadata.md#trigger-metadata>). These properties can be used as part of binding expressions in other bindings or as parameters in your code, for language workers that provide this access to message metadata. 

The message metadata properties are members of the [CloudQueueMessage] class.
The message metadata properties can be accessed from `context.triggerMetadata`.
The message metadata properties can be accessed from the passed `$TriggerMetadata` parameter.

|Property|Type|Description|
|--------|----|-----------|
|`QueueTrigger`|`string`|Queue payload (if a valid string). If the queue message payload is a string, `QueueTrigger` has the same value as the variable named by the `name` property in *function.json*.|
|`DequeueCount`|`long`|The number of times this message has been dequeued.|
|`ExpirationTime`|`DateTimeOffset`|The time that the message expires.|
|`Id`|`string`|Queue message ID.|
|`InsertionTime`|`DateTimeOffset`|The time that the message was added to the queue.|
|`NextVisibleTime`|`DateTimeOffset`|The time that the message will next be visible.|
|`PopReceipt`|`string`|The message's pop receipt.|

The following message metadata properties can be accessed from the passed binding parameter (`msg` in previous [examples](#example)).

|Property|Description|
|--------|----------|
|`body`| Queue payload as a string.|
|`dequeue_count`| The number of times this message has been dequeued.|
|`expiration_time`|The time that the message expires.|
|`id`| Queue message ID.|
|`insertion_time`|The time that the message was added to the queue.|
|`time_next_visible`|The time that the message will next be visible.|
|`pop_receipt`|The message's pop receipt.|
