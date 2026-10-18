---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_openai_assistantcreate_out"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-assistantcreate-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure OpenAI assistant create output binding for Azure Functions

**Learn page, split into 2 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-assistantcreate-output)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Azure OpenAI assistant create output binding to create Azure OpenAI assistants from your function code executions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-assistantcreate-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-assistantcreate-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Warning**
> The Azure OpenAI extension for Azure Functions retires on April 20, 2027. Preview extension bundle version 4.60.0 and later don't include the extension.
>
> Migrate to the OpenAI, Microsoft Foundry, or Azure AI Search SDKs directly, depending on your scenario. Existing apps can use preview extension bundle versions earlier than 4.60.0 by setting the version range to `[4.*, 4.60.0)` in `host.json`. .NET apps can continue using the corresponding Azure OpenAI extension NuGet packages directly. Neither pinning an older bundle nor continuing to use the NuGet packages extends support beyond April 20, 2027.

The Azure OpenAI assistant create output binding allows you to create a new assistant chat bot from your function code execution.

For information on setup and configuration details of the Azure OpenAI extension, see [Azure OpenAI extensions for Azure Functions](<../functions_bindings_openai/_index.md>). To learn more about Azure OpenAI assistants, see [Azure OpenAI Assistants API](https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/assistants).

> **Note**
> References and examples are only provided for the [Node.js v4 model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node).
> **Note**
> References and examples are only provided for the [Python v2 model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python#programming-model).
> **Note**
> While both C# process models are supported, only [isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide) examples are provided.

## Sections (read in order)

1. [Example](<01_Example.md>)
2. [Connections](<02_Connections.md>)
