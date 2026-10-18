---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_dapr_output_invoke"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-invoke"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dapr Invoke output binding for Azure Functions

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-invoke)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to send data to a Dapr Invoke output binding during function execution in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-invoke](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-dapr-output-invoke); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Warning**
> The Dapr extension for Azure Functions retires on April 20, 2027, and is scheduled for removal from extension bundles on that date. The removal applies to main extension bundle version 4.42.0 and later and preview extension bundle version 4.60.0 and later.
>
> This removal also applies to those bundle versions preinstalled or cached in Linux hosting images or distributed through Windows hosting.
>
> Migrate to [Dapr client SDKs](https://docs.dapr.io/developing-applications/sdks/) or [Dapr HTTP APIs](https://docs.dapr.io/reference/api/) directly from your function code, and replace Dapr triggers with HTTP-triggered functions that receive Dapr callbacks. Existing apps can temporarily pin the main bundle to `[4.*, 4.42.0)` or the preview bundle to `[4.*, 4.60.0)` in `host.json`. .NET apps can continue using the corresponding Dapr extension NuGet packages directly. Neither pinning an older bundle nor continuing to use the NuGet packages extends support beyond April 20, 2027, or changes the removal date.

The Dapr invoke output binding allows you to invoke another Dapr application during a function execution.

For information on setup and configuration details of the Dapr extension, see the [Dapr extension overview](<../functions_bindings_dapr/_index.md>).

## Sections (read in order)

1. [Example](<01_Example.md>)
2. [Attributes](<02_Attributes.md>)
3. [Configuration](<03_Configuration.md>)
4. [Usage](<04_Usage.md>)
