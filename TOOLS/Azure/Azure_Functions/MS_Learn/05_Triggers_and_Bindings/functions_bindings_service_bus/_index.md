---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_service_bus"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Service Bus bindings for Azure Functions

**Learn page, split into 6 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to send Azure Service Bus triggers and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions integrates with [Azure Service Bus](https://azure.microsoft.com/services/service-bus) via [triggers and bindings](<../functions_triggers_bindings/_index.md>). Integrating with Service Bus allows you to build functions that react to and send queue or topic messages.

| Action | Type |
|---------|---------|
| Run a function when a Service Bus queue or topic message is created | [Trigger](<../functions_bindings_service_bus_trigger/_index.md>) |
| Send Azure Service Bus messages |[Output binding](<../functions_bindings_service_bus_output/_index.md>) |

## Sections (read in order)

1. [Install extension](<01_Install_extension.md>)
2. [Install bundle](<02_Install_bundle.md>)
3. [Binding types](<03_Binding_types.md>)
4. [SDK Binding Types](<04_SDK_Binding_Types.md>)
5. [host.json settings](<05_host_json_settings.md>)
6. [Next steps](<06_Next_steps.md>)
