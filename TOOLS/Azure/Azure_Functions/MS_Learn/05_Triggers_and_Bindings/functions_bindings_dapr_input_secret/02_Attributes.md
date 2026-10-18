---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_input_secret/02_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-input-secret"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Secret input binding for Azure Functions - Attributes

[← Example](<01_Example.md>) · [Configuration →](<03_Configuration.md>) · section 2/4 of [Dapr Secret input binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to access Dapr Secret input binding data during function execution in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-input-secret](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-input-secret); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**In-process**

In the [in-process model](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), use the `DaprSecret` to define a Dapr secret input binding, which supports these parameters:

| Parameter | Description |
| --------- | ----------- |
| **SecretStoreName** | The name of the secret store to get the secret. |
| **Key** | The key identifying the name of the secret to get. |
| **Metadata** | _Optional._ An array of metadata properties in the form `"key1=value1&key2=value2"`. |

**Isolated process**

In the [isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>), use the `DaprSecretInput` to define a Dapr secret input binding, which supports these parameters:

| Parameter | Description |
| --------- | ----------- |
| **SecretStoreName** | The name of the secret store to get the secret. |
| **Key** | The key identifying the name of the secret to get. |
| **Metadata** | _Optional._ An array of metadata properties in the form `"key1=value1&key2=value2"`. |

---

## Annotations

The `DaprSecretInput` annotation allows you to have your function access a secret. 

| Element | Description |
| ------- | ----------- |
| **secretStoreName** | The name of the Dapr secret store. |
| **key** | The secret key value. |
| **metadata** | _Optional_. The metadata values. |
