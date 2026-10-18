---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_openai_semanticsearch_inpu/01_Example_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-semanticsearch-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure OpenAI Semantic Search Input Binding for Azure Functions - Example + Attributes

[← overview](<_index.md>) · [Annotations →](<02_Annotations.md>) · section 1/6 of [Azure OpenAI Semantic Search Input Binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to use the Azure OpenAI semantic search input binding to use semantic search on your embeddings during function execution in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-semanticsearch-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai-semanticsearch-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Example

Go support isn't currently available for this binding.

This example shows how to perform a semantic search on a file.

This example shows how to perform a semantic search on a file.  

This example shows how to perform a semantic search on a file.

This example shows how to perform a semantic search on a file.

Here's the _function.json_ file for prompting a file:

For more information about *function.json* file properties, see the [Configuration](#configuration) section.

This example shows how to perform a semantic search on a file.

Apply the `SemanticSearchInput` attribute to define a semantic search input binding, which supports these parameters:

| Parameter | Description |
| --------- | ----------- |
| **SearchConnectionName** | The name of an app setting or environment variable that contains the connection string value. This property supports binding expressions. |
| **Collection** | The name of the collection or table or index to search. This property supports binding expressions.|
| **Query** |  The semantic query text to use for searching. This property supports binding expressions.|
| **EmbeddingsModel** | _Optional_. The ID of the model to use for embeddings. The default value is `text-embedding-3-small`. This property supports binding expressions.|
| **ChatModel** | _Optional_. Gets or sets the name of the Large Language Model to invoke for chat responses. The default value is `gpt-3.5-turbo`. This property supports binding expressions.|
| **AIConnectionName** |  _Optional_. Gets or sets the name of the configuration section for AI service connectivity settings. For Azure OpenAI: If specified, looks for "Endpoint" and "Key" values in this configuration section. If not specified or the section doesn't exist, falls back to environment variables: AZURE_OPENAI_ENDPOINT and AZURE_OPENAI_KEY. For user-assigned managed identity authentication, this property is required. For OpenAI service (non-Azure), set the OPENAI_API_KEY environment variable.|
| **SystemPrompt** | _Optional_. Gets or sets the system prompt to use for prompting the large language model. The system prompt is appended with knowledge that is fetched as a result of the `Query`. The combined prompt is sent to the OpenAI Chat API. This property supports binding expressions.|
| **MaxKnowledgeCount** | _Optional_. Gets or sets the number of knowledge items to inject into the `SystemPrompt`.|
| **IsReasoningModel** | _Optional_. Gets or sets a value indicating whether the chat completion model is a reasoning model. This option is experimental and associated with the reasoning model until all models have parity in the expected properties, with a default value of `false`.|
