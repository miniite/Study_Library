---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_reliable_event_processing/04_Handling_failure_states"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reliable-event-processing"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Reliable event processing with Azure Functions and Event Hubs - Handling failure states

[← Retry mechanisms and policies](<03_Retry_mechanisms_and_policies.md>) · [Migration strategies for Event Grid triggers →](<05_Migration_strategies_for_Event_Gri.md>) · section 4/5 of [Reliable event processing with Azure Functions and Event Hubs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to use Azure Event Hubs with Azure Functions to reliably process real-time streaming events at scale, including error-handling and circuit breaker patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reliable-event-processing](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reliable-event-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your app might be able to acceptably handle a few errors in event processing. However, you should also be prepared to handle persistent failure state, which might occur as a result of failures in downstream processing. In such a failure state, such as a downstream data store being offline, your function should stop triggering on events until the system reaches a healthy state. 

### Circuit breaker pattern

When you implement the _circuit breaker_ pattern, your app can effectively pause event processing and then resume it at a later time after issues are resolved. 

There are two components required to implement a circuit breaker in an event stream process:

- Shared state across all instances to track and monitor health of the circuit.
- A primary process that can manage the circuit state, as either `open` or `closed`.

Implementation details can vary, but to share state among instances you need a storage mechanism. You can store state in Azure Storage, a Redis cache, or any other persistent service that can be accessed by your function app instances.

Both [Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/what-is-durable-task) and [Azure Logic Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../logic-apps/logic-apps-overview) provide infrastructure to manage workflows and circuit states. This article describes using Logic Apps to pause and restart function executions, giving you the control required to implement the circuit breaker pattern.

### Define a failure threshold across instances

Persisted shared external state is required to monitor the health of the circuit when multiple instances are processing events simultaneously. You can then monitor this persisted state based on rules that indicate a failure state, such as:

>When there are more than 100 event failures within a 30-second period across all instances, break the circuit to stop triggering on new events.

The implementation details for this monitoring logic vary depending on your specific app needs, but in general you must create a system that:

1. Logs failures to persisted storage.
1. Inspect the rolling count when new failures are logged to determine if the event failure threshold is met.
1. When this threshold is met, emit an event telling the system to break the circuit.

### Managing circuit state with Azure Logic Apps

Azure Logic Apps includes built-in connectors to different services, features, and stateful orchestrations. It's a natural choice to manage circuit state. After detecting when a circuit must break, you can build a logic app to implement this workflow:

1. Trigger an Event Grid workflow that stops the function processing. 
1. Send a notification email that includes an option to restart the workflow.

To learn how to disable and reenable specific functions by using app settings, see [How to disable functions in Azure Functions](<../../06_Hosting_Scale_and_Networking/disable_function.md>).  

The email recipient can investigate the health of the circuit and, when appropriate, restart the circuit through a link in the notification email. As the workflow restarts the function, it processes events from the last event hub checkpoint.

When you use this approach, you don't lose any events, you process events in order, and you can break the circuit as long as necessary.
