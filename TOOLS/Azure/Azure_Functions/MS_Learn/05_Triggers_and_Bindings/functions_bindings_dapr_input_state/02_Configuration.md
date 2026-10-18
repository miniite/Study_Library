---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_input_state/02_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-input-state"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr State input binding for Azure Functions - Configuration

[← Example](<01_Example.md>) · [Usage →](<03_Usage.md>) · section 2/3 of [Dapr State input binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to provide Dapr State input binding data during a function execution in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-input-state](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-input-state); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Node.js v4**

The following table explains the binding configuration properties that you set in the code.

|Property | Description |
|-----------------------|-------------|
|**stateStore** | The name of the state store. |
|**key** | The name of the key to retrieve from the specified state store. |
 
**Node.js v3**

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description |
|-----------------------|-------------|
|**stateStore** | The name of the state store. |
|**key** | The name of the key to retrieve from the specified state store. |

---

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description |
|-----------------------|-------------|
|**key** | The name of the key to retrieve from the specified state store. |
|**stateStore** | The name of the state store. |

**Python v2**

The following table explains the binding configuration properties for `@dapp.dapr_state_input` that you set in your Python code.

|Property | Description |
|---------|-------------|
|**state_store** | The name of the state store. |
|**key** | The secret key value. The name of the key to retrieve from the specified state store. |

**Python v1**

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description |
|-----------------------|-------------|
|**stateStore** | The name of the state store. |
|**key** | The name of the key to retrieve from the specified state store. |

--- 

See the [Example section](#example) for complete examples.
