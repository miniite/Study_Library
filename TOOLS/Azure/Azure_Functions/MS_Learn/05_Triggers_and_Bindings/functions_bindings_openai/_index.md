---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_openai"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure OpenAI extension for Azure Functions

**Learn page, split into 2 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to configure the Azure OpenAI extension to be able to integrate your Azure Functions code executions with Azure OpenAI APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-openai); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Warning**
> The Azure OpenAI extension for Azure Functions retires on April 20, 2027. Preview extension bundle version 4.60.0 and later don't include the extension.
>
> Migrate to the OpenAI, Microsoft Foundry, or Azure AI Search SDKs directly, depending on your scenario. Existing apps can use preview extension bundle versions earlier than 4.60.0 by setting the version range to `[4.*, 4.60.0)` in `host.json`. .NET apps can continue using the corresponding Azure OpenAI extension NuGet packages directly. Neither pinning an older bundle nor continuing to use the NuGet packages extends support beyond April 20, 2027.

The Azure OpenAI extension for Azure Functions implements a set of triggers and bindings that enable you to easily integrate features and behaviors of [Azure OpenAI in Foundry Models](https://learn.microsoft.com/en-us/azure/ai-services/openai/overview) into your function code executions. 

Azure Functions is an event-driven compute service that provides a set of [triggers and bindings](<../functions_triggers_bindings/_index.md>) to easily connect with other Azure services. 

With the integration between Azure OpenAI and Functions, you can build functions that can:

| Action  | Trigger/binding type |
|---------|-----------|
| Use a standard text prompt for content completion | [Azure OpenAI text completion input binding](<../functions_bindings_openai_textcompletion_inpu/_index.md>) |
| Respond to an assistant request to call a function | [Azure OpenAI assistant trigger](<../functions_bindings_openai_assistant_trigger/_index.md>) |
| Create an assistant | [Azure OpenAI assistant create output binding](<../functions_bindings_openai_assistantcreate_out/_index.md>) |
| Message an assistant | [Azure OpenAI assistant post input binding](<../functions_bindings_openai_assistantpost_input/_index.md>) |
| Get assistant history | [Azure OpenAI assistant query input binding](<../functions_bindings_openai_assistantquery_inpu/_index.md>) |
| Read text embeddings | [Azure OpenAI embeddings input binding](<../functions_bindings_openai_embeddings_input/_index.md>) |
| Write to a vector database | [Azure OpenAI embeddings store output binding](<../functions_bindings_openai_embeddingsstore_out/_index.md>) |
| Read from a vector database | [Azure OpenAI semantic search input binding](<../functions_bindings_openai_semanticsearch_inpu/_index.md>) |

## Sections (read in order)

1. [Install extension](<01_Install_extension.md>)
2. [Connections](<02_Connections.md>)
