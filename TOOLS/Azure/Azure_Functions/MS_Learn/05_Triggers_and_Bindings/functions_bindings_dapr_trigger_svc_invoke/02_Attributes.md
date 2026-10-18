---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_trigger_svc_invoke/02_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-trigger-svc-invoke"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Service Invocation trigger for Azure Functions - Attributes

[← Example](<01_Example.md>) · [Configuration →](<03_Configuration.md>) · section 2/4 of [Dapr Service Invocation trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to run Azure Functions as Dapr service invocation data changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-trigger-svc-invoke](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-trigger-svc-invoke); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**In-process**

In the [in-process model](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), use the `DaprServiceInvocationTrigger` to trigger a Dapr service invocation binding, which supports the following properties.

| Parameter | Description |
| --------- | ----------- |
| **MethodName** | _Optional._ The name of the method the Dapr caller should use. If not specified, the name of the function is used as the method name. |

**Isolated process**

In the [isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>), use the `DaprServiceInvocationTrigger` to define a Dapr service invocation trigger, which supports these parameters:

| Parameter | Description |
| --------- | ----------- |
| **MethodName** | _Optional._ The name of the method the Dapr caller should use. If not specified, the name of the function is used as the method name. |

---

## Annotations

The `DaprServiceInvocationTrigger` annotation allows you to create a function that gets invoked by Dapr runtime. 

| Element | Description |
| ------- | ----------- |
| **methodName** | The method name. |
