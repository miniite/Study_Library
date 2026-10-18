---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_openai_embeddingsstore_out"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-embeddingsstore-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure OpenAI embeddings store output binding for Azure Functions

**Learn page, split into 6 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-embeddingsstore-output)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Azure OpenAI embeddings store output binding to write searchable content to a semantic document store during function execution in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-embeddingsstore-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-embeddingsstore-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Warning**
> The Azure OpenAI extension for Azure Functions retires on April 20, 2027. Preview extension bundle version 4.60.0 and later don't include the extension.
>
> Migrate to the OpenAI, Microsoft Foundry, or Azure AI Search SDKs directly, depending on your scenario. Existing apps can use preview extension bundle versions earlier than 4.60.0 by setting the version range to `[4.*, 4.60.0)` in `host.json`. .NET apps can continue using the corresponding Azure OpenAI extension NuGet packages directly. Neither pinning an older bundle nor continuing to use the NuGet packages extends support beyond April 20, 2027.

The Azure OpenAI embeddings store output binding allows you to write files to a semantic document store that can be referenced later in a semantic search.

For information on setup and configuration details of the Azure OpenAI extension, see [Azure OpenAI extensions for Azure Functions](<../functions_bindings_openai/_index.md>). To learn more about semantic ranking in Azure AI Search, see [Semantic ranking in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/semantic-search-overview).

> **Note**
> References and examples are only provided for the [Node.js v4 model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node).
> **Note**
> References and examples are only provided for the [Python v2 model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python#programming-model).
> **Note**
> While both C# process models are supported, only [isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide) examples are provided.

## Sections (read in order)

1. [Example + Attributes](<01_Example_Attributes.md>)
2. [Annotations](<02_Annotations.md>)
3. [Decorators](<03_Decorators.md>)
4. [Configuration](<04_Configuration.md>)
5. [Configuration](<05_Configuration.md>)
6. [Connections](<06_Connections.md>)
