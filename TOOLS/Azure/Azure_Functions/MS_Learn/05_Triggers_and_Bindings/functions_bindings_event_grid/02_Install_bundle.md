---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_grid/02_Install_bundle"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Grid bindings for Azure Functions - Install bundle

[← Install extension](<01_Install_extension.md>) · [Binding types →](<03_Binding_types.md>) · section 2/4 of [Azure Event Grid bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Understand how to handle Event Grid events in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To be able to use this binding extension in your app, make sure that the *host.json* file in the root of your project contains this `extensionBundle` reference:

```json
{
    "version": "2.0",
    "extensionBundle": {
        "id": "Microsoft.Azure.Functions.ExtensionBundle",
        "version": "[4.0.0, 5.0.0)"
    }
}
```

In this example, the `version` value of `[4.0.0, 5.0.0)` instructs the Functions host to use a bundle version that is at least `4.0.0` but less than `5.0.0`, which includes all potential versions of 4.x. This notation effectively maintains your app on the latest available minor version of the v4.x extension bundle.

When possible, you should use the latest extension bundle major version and allow the runtime to automatically maintain the latest minor version. You can view the contents of the latest bundle on the [extension bundles release page](https://github.com/Azure/azure-functions-extension-bundles/releases/latest). For more information, see [Azure Functions extension bundles](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/extension-bundles).

Considerations for the Event Grid extension:

+ Event Grid extension versions earlier than 3.x don't support [CloudEvents schema](https://learn.microsoft.com/en-us/azure/azure-functions/../event-grid/cloudevents-schema#azure-functions). To consume this schema, instead use an HTTP trigger.

Register Event Grid triggers in code by using `app.EventGrid()`. Event Grid output bindings aren't currently supported by the Go worker; use the Azure SDK for Go directly when you need to publish events.
