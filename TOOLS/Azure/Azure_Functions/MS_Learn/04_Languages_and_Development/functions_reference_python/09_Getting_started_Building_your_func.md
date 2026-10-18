---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_python/09_Getting_started_Building_your_func"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions developer reference guide for Python apps - Getting started + Building your function app - SDK type bindings

[← Getting started + Building your function app - Triggers and bindings](<08_Getting_started_Building_your_func.md>) · [Getting started + Building your function app - Agent bindings →](<10_Getting_started_Building_your_func.md>) · section 9/16 of [Azure Functions developer reference guide for Python apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/16)** - Understand how to develop, validate, and deploy your Python code projects to Azure Functions using the Python library for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For select triggers and bindings, you can work with data types implemented by the underlying Azure SDKs and frameworks. 
By using these _SDK type bindings_, you can interact with binding data as if you were using the underlying service SDK. 
For more information, see [supported SDK type bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/03_SDK_types.md#sdk-types>).
> **Important**
> SDK type bindings support for Python is only available in the Python v2 programming model.
