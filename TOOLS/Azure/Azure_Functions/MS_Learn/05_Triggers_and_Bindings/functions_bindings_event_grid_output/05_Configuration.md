---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_grid_output/05_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Grid output binding for Azure Functions - Configuration

[← Configuration](<04_Configuration.md>) · [Usage →](<06_Usage.md>) · section 5/7 of [Azure Event Grid output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn to send an Event Grid event in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table explains the binding configuration properties that you set in the *function.json* file.

|function.json property |Description|
|---------|---------|----------------------|
|**type** | Must be set to `eventGrid`. |
|**direction** | Must be set to `out`. This parameter is set automatically when you create the binding in the Azure portal. |
|**name** | The variable name used in function code that represents the event. |
|**topicEndpointUri** | The name of an app setting that contains the URI for the custom topic, such as `MyTopicEndpointUri`. |
|**topicKeySetting** | The name of an app setting that contains an access key for the custom topic. |
|**connection**<sup>*</sup> | The value of the common prefix for the setting that contains the topic endpoint URI. For more information about the naming format of this application setting, see [Identity-based authentication](#identity-based-authentication).  | 

<sup>*</sup>Support for identity-based connections requires version 3.3.x or higher of the extension.
When you're developing locally, add your application settings in the [local.settings.json file](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local#local-settings-file) in the `Values` collection.

> **Important**
> Make sure that you set the value of `TopicEndpointUri` to the name of an app setting that contains the URI of the custom topic. Don't specify the URI of the custom topic directly in this property. The same applies when using `Connection`.

See the [Example section](#example) for complete examples.
