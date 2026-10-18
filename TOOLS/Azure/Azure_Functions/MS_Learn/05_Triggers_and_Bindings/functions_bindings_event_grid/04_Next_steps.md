---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_grid/04_Next_steps"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Grid bindings for Azure Functions - Next steps

[← Binding types](<03_Binding_types.md>) · [overview ↑](<_index.md>) · section 4/4 of [Azure Event Grid bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Understand how to handle Event Grid events in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

* If you have questions, submit an issue to the team [here](https://github.com/Azure/azure-sdk-for-net/issues)
* [Event Grid trigger][trigger]
* [Event Grid output binding][binding]
* [Run a function when an Event Grid event is dispatched](<../functions_bindings_event_grid_trigger/_index.md>)
* [Dispatch an Event Grid event](<../functions_bindings_event_grid_trigger/_index.md>)

[Azure.Messaging]: /dotnet/api/azure.messaging
[Azure.Messaging.EventGrid]: /dotnet/api/azure.messaging.eventgrid

[binding]: functions-bindings-event-grid-output.md
[trigger]: functions-bindings-event-grid-trigger.md
[extension bundle]: ./extension-bundles.md
[NuGet package]: https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.EventGrid
[Update your extensions]: ./functions-bindings-register.md

[CloudEvents schema]: ../event-grid/cloudevents-schema.md#azure-functions

[C# scripting]: ./functions-reference-csharp.md
