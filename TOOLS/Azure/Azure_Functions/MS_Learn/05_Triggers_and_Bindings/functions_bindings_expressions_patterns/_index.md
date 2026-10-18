---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_expressions_patterns"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-expressions-patterns"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions binding expressions and patterns

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-expressions-patterns)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create various Azure Functions binding expressions based on common patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-expressions-patterns](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-expressions-patterns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

One of the most powerful features of [triggers and bindings](<../functions_triggers_bindings/_index.md>) in Azure Functions is *binding expressions*. In the `function.json` file and in function parameters and code, you can use expressions that resolve to values from various sources.

Most expressions are wrapped in curly braces. For example, in a queue trigger function, `{queueTrigger}` resolves to the queue message text. If the `path` property for a blob output binding is `container/{queueTrigger}` and a queue message `HelloWorld` triggers the function, a blob named `HelloWorld` is created.

## Sections (read in order)

1. [App settings](<01_App_settings.md>)
2. [Trigger file name](<02_Trigger_file_name.md>)
3. [Trigger metadata](<03_Trigger_metadata.md>)
4. [JSON payloads](<04_JSON_payloads.md>)
