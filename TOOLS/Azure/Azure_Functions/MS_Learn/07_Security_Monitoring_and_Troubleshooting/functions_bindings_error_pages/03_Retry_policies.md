---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_bindings_error_pages/03_Retry_policies"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions error handling and retries - Retry policies

[← Retries](<02_Retries.md>) · [Retry policies - Retry strategies →](<04_Retry_policies_Retry_strategies.md>) · section 3/7 of [Azure Functions error handling and retries](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to handle errors and retry events in Azure Functions, with links to specific binding errors, including information on retry policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With Azure Functions, you can define retry policies for specific trigger types. The runtime enforces these retry policies. The following trigger types currently support retry policies:

- [Azure Cosmos DB](<../../05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_trigger/_index.md>)
- [Event Hubs](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs_trigger/_index.md>)
- [Kafka](<../../05_Triggers_and_Bindings/functions_bindings_kafka_trigger/_index.md>)
- [Timer](<../../05_Triggers_and_Bindings/functions_bindings_timer/_index.md>)

Retry support is the same for both v1 and v2 Python programming models.

The retry policy tells the runtime to rerun a failed execution until either successful completion occurs or the maximum number of retries is reached.

A retry policy is evaluated when a function that a supported trigger type executes raises an uncaught exception. As a best practice, you should catch all exceptions in your code and raise new exceptions for any errors that you want to result in a retry.

> **Important**
> Event Hubs checkpoints aren't written until after the retry policy for the execution finishes. Because of this behavior, progress on the specific partition is paused until the current batch finishes processing. For more information, see [Reliable event processing with Azure Functions and Event Hubs](<../../05_Triggers_and_Bindings/functions_reliable_event_processing/_index.md>).
>
> Version 5.x of the Event Hubs extension supports extra retry capabilities for interactions between the Azure Functions host and the event hub. For more information, see `clientRetryOptions` in the [Event Hubs host.json reference](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs/_index.md>).
