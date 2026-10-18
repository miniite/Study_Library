---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/event_grid_how_tos"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to work with Event Grid triggers and bindings in Azure Functions

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos)

<!-- explainer:start -->
> **From Microsoft Learn** - Contains various procedures for integrating Azure Event Grid and Azure Functions using triggers and bindings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos](https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions provides built-in integration with Azure Event Grid by using [triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>). This article shows you how to configure and locally evaluate your Event Grid trigger and bindings. For more information about Event Grid trigger and output binding definitions and examples, see one of the following reference articles:

+ [Azure Event Grid bindings Overview](<../../05_Triggers_and_Bindings/functions_bindings_event_grid/_index.md>)
+ [Azure Event Grid trigger for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_event_grid_trigger/_index.md>) 
+ [Azure Event Grid output binding for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_event_grid_output/_index.md>)

## Sections (read in order)

1. [Create an event subscription](<01_Create_an_event_subscription.md>)
2. [Obtain the system key](<02_Obtain_the_system_key.md>)
3. [Create the subscription](<03_Create_the_subscription.md>)
4. [Local testing with viewer web app](<04_Local_testing_with_viewer_web_app.md>)
5. [Create a viewer web app](<05_Create_a_viewer_web_app.md>)
6. [Manually post the request](<06_Manually_post_the_request.md>)
