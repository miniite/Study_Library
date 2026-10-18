---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Extension for Azure Functions

**Learn page, split into 9 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to use the Dapr triggers and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Warning**
> The Dapr extension for Azure Functions retires on April 20, 2027, and is scheduled for removal from extension bundles on that date. The removal applies to main extension bundle version 4.42.0 and later and preview extension bundle version 4.60.0 and later.
>
> This removal also applies to those bundle versions preinstalled or cached in Linux hosting images or distributed through Windows hosting.
>
> Migrate to [Dapr client SDKs](https://docs.dapr.io/developing-applications/sdks/) or [Dapr HTTP APIs](https://docs.dapr.io/reference/api/) directly from your function code, and replace Dapr triggers with HTTP-triggered functions that receive Dapr callbacks. Existing apps can temporarily pin the main bundle to `[4.*, 4.42.0)` or the preview bundle to `[4.*, 4.60.0)` in `host.json`. .NET apps can continue using the corresponding Dapr extension NuGet packages directly. Neither pinning an older bundle nor continuing to use the NuGet packages extends support beyond April 20, 2027, or changes the removal date.

The Dapr Extension for Azure Functions is a set of tools and services that allow developers to easily integrate Azure Functions with the [Distributed Application Runtime (Dapr)](https://docs.dapr.io/) platform. 

Azure Functions is an event-driven compute service that provides a set of [triggers and bindings](<../functions_triggers_bindings/_index.md>) to easily connect with other Azure services. Dapr provides a set of building blocks and best practices for building distributed applications, including microservices, state management, pub/sub messaging, and more.

With the integration between Dapr and Functions, you can build functions that react to events from Dapr or external systems.

| Action  | Direction | Type |
|---------|-----------|------|
| Trigger on a Dapr input binding | N/A | [daprBindingTrigger](<../functions_bindings_dapr_trigger/_index.md>) |
| Trigger on a Dapr service invocation | N/A | [daprServiceInvocationTrigger](<../functions_bindings_dapr_trigger_svc_invoke/_index.md>) |
| Trigger on a Dapr topic subscription | N/A | [daprTopicTrigger](<../functions_bindings_dapr_trigger_topic/_index.md>) |
| Pull in Dapr state for an execution | In | [daprState](<../functions_bindings_dapr_input_state/_index.md>) |
| Pull in Dapr secrets for an execution | In | [daprSecret](<../functions_bindings_dapr_input_secret/_index.md>) |
| Save a value to a Dapr state | Out | [daprState](<../functions_bindings_dapr_output_state/_index.md>) |
| Invoke another Dapr app | Out | [daprInvoke](<../functions_bindings_dapr_output_invoke/_index.md>) |
|Publish a message to a Dapr topic | Out | [daprPublish](<../functions_bindings_dapr_output_publish/_index.md>) |
| Send a value to a Dapr output binding | Out | [daprBinding](<../functions_bindings_dapr_output/_index.md>) |

## Sections (read in order)

1. [Install extension + Install bundle](<01_Install_extension_Install_bundle.md>)
2. [Migrate from the Dapr extension](<02_Migrate_from_the_Dapr_extension.md>)
3. [Dapr enablement](<03_Dapr_enablement.md>)
4. [Dapr ports and listeners](<04_Dapr_ports_and_listeners.md>)
5. [Binding types](<05_Binding_types.md>)
6. [Try out the Dapr Extension for Azure Functions](<06_Try_out_the_Dapr_Extension_for_Azu.md>)
7. [Try out the Dapr Extension for Azure Functions](<07_Try_out_the_Dapr_Extension_for_Azu.md>)
8. [Try out the Dapr Extension for Azure Functions](<08_Try_out_the_Dapr_Extension_for_Azu.md>)
9. [Troubleshooting](<09_Troubleshooting.md>)
