---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_trigger_svc_invoke/03_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-trigger-svc-invoke"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Service Invocation trigger for Azure Functions - Configuration

[← Attributes](<02_Attributes.md>) · [Usage →](<04_Usage.md>) · section 3/4 of [Dapr Service Invocation trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to run Azure Functions as Dapr service invocation data changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-trigger-svc-invoke](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-trigger-svc-invoke); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Node.js v4**

The following table explains the binding configuration properties that you set in the code.

|Property | Description| 
|-----------------------|------------|
|**type** | Must be set to `daprServiceInvocationTrigger`.|
|**name** | The name of the variable that represents the Dapr data in function code. |

 
**Node.js v3**

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description| 
|-----------------------|------------|
|**type** | Must be set to `daprServiceInvocationTrigger`.|
|**name** | The name of the variable that represents the Dapr data in function code. |

---

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description|
|-----------------------|------------|
|**type** | Must be set to `daprServiceInvocationTrigger`.|
|**name** | The name of the variable that represents the Dapr data in function code. |

**Python v2**

The following table explains the binding configuration properties for `@dapp.dapr_service_invocation_trigger` that you set in your Python code.

|Property | Description|
|---------|------------|
|**method_name** | The name of the variable that represents the Dapr data. |

**Python v1**

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description| 
|-----------------------|------------|
|**type** | Must be set to `daprServiceInvocationTrigger`.|
|**name** | The name of the variable that represents the Dapr data in function code. | 

---

See the [Example section](#example) for complete examples.
