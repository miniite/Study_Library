---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_input_secret/03_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-input-secret"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Secret input binding for Azure Functions - Configuration

[← Attributes](<02_Attributes.md>) · [Usage →](<04_Usage.md>) · section 3/4 of [Dapr Secret input binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to access Dapr Secret input binding data during function execution in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-input-secret](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-input-secret); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Node.js v4**

The following table explains the binding configuration properties that you set in the code.

|Property | Description |
|-----------------------|-------------|
|**key** | The secret key value. |
|**secretStoreName** | Name of the secret store as defined in the _local-secret-store.yaml_ component file. |
|**metadata** | The metadata namespace. |
 
**Node.js v3**

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description |
|-----------------------|-------------|
|**key** | The secret key value. |
|**secretStoreName** | Name of the secret store as defined in the _local-secret-store.yaml_ component file. |
|**metadata** | The metadata namespace. |

---

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description |
|-----------------------|-------------|
|**key** | The secret key value. |
|**secretStoreName** | Name of the secret store as defined in the _local-secret-store.yaml_ component file. |
|**metadata** | The metadata namespace. |

**Python v2**

The following table explains the binding configuration properties for `@dapp.dapr_secret_input` that you set in your Python code.

|Property | Description |
|---------|-------------|
|**secret_store_name** | The name of the secret store. |
|**key** | The secret key value. |
|**metadata** | The metadata namespace. |

**Python v1**

The following table explains the binding configuration properties that you set in the function.json file.

|function.json property | Description |
|-----------------------|-------------|
|**key** | The secret key value. |
|**secretStoreName** | Name of the secret store as defined in the _local-secret-store.yaml_ component file. |
|**metadata** | The metadata namespace. |

---

See the [Example section](#example) for complete examples.
