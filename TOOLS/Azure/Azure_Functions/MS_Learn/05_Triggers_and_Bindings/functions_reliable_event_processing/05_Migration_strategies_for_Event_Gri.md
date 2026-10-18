---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_reliable_event_processing/05_Migration_strategies_for_Event_Gri"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reliable-event-processing"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reliable event processing with Azure Functions and Event Hubs - Migration strategies for Event Grid triggers

[← Handling failure states](<04_Handling_failure_states.md>) · [overview ↑](<_index.md>) · section 5/5 of [Reliable event processing with Azure Functions and Event Hubs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to use Azure Event Hubs with Azure Functions to reliably process real-time streaming events at scale, including error-handling and circuit breaker patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reliable-event-processing](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reliable-event-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you migrate an existing function app between regions or between some plans, you must recreate the app during the migration process. In this case, during the migration process, you might have two apps that both can consume from the same event stream and write to the same output destination. 

To avoid event data loss or duplication during the migration process, consider [using consumer groups](https://learn.microsoft.com/en-us/azure/azure-functions/../event-hubs/event-hubs-features#consumer-groups):

1. Create a new consumer group for the new target app.

1. Configure the trigger in the new app to use this new consumer group. 

    By using this approach, both apps can process events independently during validation.

1. Validate that the new app is processing events correctly.
 
1. Stop the original app or remove its subscription or consumer group.

## Related resources

- [Reliable event processing samples](https://github.com/jeffhollan/functions-csharp-eventhub-ordered-processing)
- [Azure Durable Entity circuit breaker](https://github.com/jeffhollan/functions-durable-actor-circuitbreaker)
- [Azure Functions error handling](<../../07_Security_Monitoring_and_Troubleshooting/functions_bindings_error_pages/_index.md>)
- [Automate resizing uploaded images using Event Grid](https://learn.microsoft.com/en-us/azure/azure-functions/../event-grid/resize-images-on-storage-blob-upload-event)
- [Create a function that integrates with Azure Logic Apps](<../../03_Tutorials/functions_twitter_email/_index.md>)
