---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_csharp/12_Retry_policies"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions legacy C# script (.csx) developer reference - Retry policies

[← Referencing custom assemblies](<11_Referencing_custom_assemblies.md>) · [Binding at runtime →](<13_Binding_at_runtime.md>) · section 12/48 of [Azure Functions legacy C# script (.csx) developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/48)** - Understand how to develop Azure Functions using C# script.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Functions supports two built-in retry policies. For more information, see [Retry policies](<../../07_Security_Monitoring_and_Troubleshooting/functions_bindings_error_pages/03_Retry_policies.md#retry-policies>).

**Fixed delay**

Here's the retry policy in the *function.json* file:

```json
{
    "disabled": false,
    "bindings": [
        {
            ....
        }
    ],
    "retry": {
        "strategy": "fixedDelay",
        "maxRetryCount": 4,
        "delayInterval": "00:00:10"
    }
}
```

|*function.json*&nbsp;property  | Description |
|---------|-------------|
|strategy|Use `fixedDelay`.|
|maxRetryCount|Required. The maximum number of retries allowed per function execution. `-1` means to retry indefinitely.|
|delayInterval|The delay that's used between retries. Specify it as a string with the format `HH:mm:ss`.|

**Exponential backoff**

Here's the retry policy in the *function.json* file:

```json
{
    "disabled": false,
    "bindings": [
        {
            ....
        }
    ],
    "retry": {
        "strategy": "exponentialBackoff",
        "maxRetryCount": 5,
        "minimumInterval": "00:00:10",
        "maximumInterval": "00:15:00"
    }
}
```

|*function.json*&nbsp;property  | Description |
|---------|-------------|
|strategy|Use `exponentialBackoff`.|
|maxRetryCount|Required. The maximum number of retries allowed per function execution. `-1` means to retry indefinitely.|
|minimumInterval|The minimum retry delay. Specify it as a string with the format `HH:mm:ss`.|
|maximumInterval|The maximum retry delay. Specify it as a string with the format `HH:mm:ss`.|

---

<a name="imperative-bindings"></a>
