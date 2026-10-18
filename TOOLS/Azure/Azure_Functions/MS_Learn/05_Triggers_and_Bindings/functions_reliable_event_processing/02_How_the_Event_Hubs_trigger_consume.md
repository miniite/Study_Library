---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_reliable_event_processing/02_How_the_Event_Hubs_trigger_consume"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reliable-event-processing"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reliable event processing with Azure Functions and Event Hubs - How the Event Hubs trigger consumes events

[← Challenges of event streams in distributed systems](<01_Challenges_of_event_streams_in_dis.md>) · [Retry mechanisms and policies →](<03_Retry_mechanisms_and_policies.md>) · section 2/5 of [Reliable event processing with Azure Functions and Event Hubs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to use Azure Event Hubs with Azure Functions to reliably process real-time streaming events at scale, including error-handling and circuit breaker patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reliable-event-processing](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reliable-event-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions consumes events from an event hub by cycling through the following steps:

1. The trigger creates and persists a pointer in Azure Storage for each partition of the event hub.
2. The trigger receives new events in a batch (by default), and the host tries to trigger the function, supplying the batch of events for processing.
3. When the function completes execution, with or without exceptions, the trigger advances the pointer and saves a checkpoint to the default host storage account.
4. If conditions prevent function execution from completing, the host can't advance the pointer. When the pointer can't advance, subsequent executions reprocess the same events.

This behavior reveals a few important points:

- Unhandled exceptions might cause you to lose events:  

    Function executions that raise an exception continue to progress the pointer. Setting a [retry policy](#retry-policies) or other retry logic delays advancing the pointer until the entire retry completes.

- Functions guarantees _at-least-once_ delivery: 

    Your code and dependent systems might need to account for the fact that the same event could be processed twice. For more information, see [Designing Azure Functions for identical input](<../functions_idempotent.md>).
- Checkpoint state is stored in Azure Storage:

    The trigger persists the checkpoint (processing pointer) in the storage account configured by the `AzureWebJobsStorage` setting of the function app. This stored checkpoint reference means: 

   + When you change `AzureWebJobsStorage` to reference a different storage account, the function starts processing from a new position, which can result in events being reprocessed. 
   + When an event hub is deleted and recreated, the event stream position (such as sequence numbers and offsets) is reset while stored checkpoint references remain unchanged. In this scenario, the function might not process new events until the checkpoint is manually deleted.

## Handling exceptions

While all function code should include a [try/catch block](<../../07_Security_Monitoring_and_Troubleshooting/functions_bindings_error_pages/_index.md>) at the highest level of code, having a `catch` block is even more important for functions that consume Event Hubs events. That way, when an exception is raised, the catch block handles the error before the pointer progresses.
