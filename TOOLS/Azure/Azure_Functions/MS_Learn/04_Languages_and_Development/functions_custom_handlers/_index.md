---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_custom_handlers"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-custom-handlers"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions custom handlers

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-custom-handlers)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to use Azure Functions with any language or runtime version.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-custom-handlers](https://learn.microsoft.com/en-us/azure/azure-functions/functions-custom-handlers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Tip**
> **Looking for Go?** Go is now supported as a first-class language on Azure Functions (public preview). See the [Go developer reference](<../functions_reference_go/_index.md>) and [Go quickstart](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>) to get started.

Azure Functions executes your app code by using language-specific handlers. These language-specific handlers allow Functions to support [most key languages](<../supported_languages/_index.md>) by default. However, you might need to run code in another language or package.

Custom handlers are lightweight web servers that receive events from the Azure Functions host process. You can use custom handlers to deploy to Azure Functions any code project that supports HTTP primitives.

Custom handlers are best suited for situations where you want to:

- Implement a function app in a language that's not currently offered out-of-the-box, such as Rust.
- Implement a function app in a runtime that's not currently featured by default, such as Deno.
- [Deploy a server](#deploy-self-hosted-mcp-servers) built with the standard MCP SDKs to Azure Functions.

With custom handlers, you can use [triggers and input and output bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>) via [extension bundles](<../../05_Triggers_and_Bindings/functions_bindings_register.md>).

Get started with Azure Functions custom handlers with [quickstarts in Rust](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>).

## Sections (read in order)

1. [Overview](<01_Overview.md>)
2. [Application structure](<02_Application_structure.md>)
3. [Examples](<03_Examples.md>)
4. [Deploying](<04_Deploying.md>)
5. [Troubleshooting and support](<05_Troubleshooting_and_support.md>)
