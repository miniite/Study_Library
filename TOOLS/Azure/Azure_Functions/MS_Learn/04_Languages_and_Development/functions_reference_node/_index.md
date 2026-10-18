---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_node"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Node.js developer reference

**Learn page, split into 24 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node)

<!-- explainer:start -->
> **From Microsoft Learn** - Develop Azure Functions using JavaScript and TypeScript with the @azure/functions npm package, including programming models, triggers, bindings, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This reference covers how to develop Azure Functions using JavaScript and TypeScript with the [`@azure/functions`](https://www.npmjs.com/package/@azure/functions) npm package. For a general overview of Azure Functions concepts shared across all languages, see the [Azure Functions developer reference](<../functions_reference/_index.md>).

| Resource | Link |
| --- | --- |
| Create your first JavaScript function | [Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)/[CLI](<../../02_Quickstarts_and_Samples/create_first_function_azure_developer_cli/_index.md>) |
| Create your first TypeScript function | [Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)/[CLI](<../../02_Quickstarts_and_Samples/create_first_function_azure_developer_cli/_index.md>) |
| Scenarios and samples | [JavaScript](<../../01_Overview_and_Resources/functions_scenarios/_index.md>)/[TypeScript](<../../01_Overview_and_Resources/functions_scenarios/_index.md>) |
| API reference | [`@azure/functions` API](https://learn.microsoft.com/en-us/javascript/api/%40azure/functions/) |

> **Note**
> This article shows content for a specific programming model version based on the selector at the top of the page. The version you choose should match your [`@azure/functions`](https://www.npmjs.com/package/@azure/functions) npm package version. You can't mix v3 and v4 functions in the same app. If you don't have the package in your `package.json`, the default is v3.

## Sections (read in order)

1. [Programming model](<01_Programming_model.md>)
2. [Building your function app](<02_Building_your_function_app.md>)
3. [Running and debugging](<03_Running_and_debugging.md>)
4. [Deployment](<04_Deployment.md>)
5. [Triggers and bindings](<05_Triggers_and_bindings.md>)
6. [Invocation context](<06_Invocation_context.md>)
7. [Logging](<07_Logging.md>)
8. [Track custom data](<08_Track_custom_data.md>)
9. [HTTP triggers](<09_HTTP_triggers.md>)
10. [HTTP triggers - HTTP request](<10_HTTP_triggers_HTTP_request.md>)
11. [HTTP triggers - HTTP response](<11_HTTP_triggers_HTTP_response.md>)
12. [HTTP triggers - HTTP streams](<12_HTTP_triggers_HTTP_streams.md>)
13. [HTTP triggers - Prerequisites](<13_HTTP_triggers_Prerequisites.md>)
14. [HTTP triggers - Enable streams](<14_HTTP_triggers_Enable_streams.md>)
15. [HTTP triggers - Stream examples](<15_HTTP_triggers_Stream_examples.md>)
16. [HTTP triggers - Stream considerations](<16_HTTP_triggers_Stream_consideration.md>)
17. [Hooks](<17_Hooks.md>)
18. [Hook best practices](<18_Hook_best_practices.md>)
19. [Scaling and concurrency](<19_Scaling_and_concurrency.md>)
20. [Node version](<20_Node_version.md>)
21. [Environment variables](<21_Environment_variables.md>)
22. [ECMAScript modules (preview)](<22_ECMAScript_modules_preview.md>)
23. [Configure function entry point](<23_Configure_function_entry_point.md>)
24. [Recommendations](<24_Recommendations.md>)
