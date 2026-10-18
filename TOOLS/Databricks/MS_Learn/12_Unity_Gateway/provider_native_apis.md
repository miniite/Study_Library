---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/provider_native_apis"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/provider-native-apis"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Provider native APIs

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/provider-native-apis)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to query foundation models using provider native APIs for OpenAI, Anthropic, Google Gemini, and TypeSafe System One on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/provider-native-apis](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/provider-native-apis); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Provider native APIs give you direct access to provider-specific API surfaces when you need features beyond the [unified OpenAI-compatible APIs](<query_model_services.md>). Use native APIs to access the latest provider-specific features or to migrate existing provider SDK code to Azure Databricks.

## Requirements

- See [Requirements](<score_foundation_models/_index.md>).
- [Install the appropriate package](<score_foundation_models/_index.md>) to your cluster based on the provider you choose.

## Available native APIs

| Provider | API | Compatible models | Supported input types |
| --- | --- | --- | --- |
| OpenAI | [OpenAI Responses API](<query_openai_responses.md>) | GPT-5 series, GPT-4o | text, image |
| Anthropic | [Anthropic Messages API](<query_anthropic_messages.md>) | Claude models | text, image |
| Google | [Google Gemini API](<query_gemini_api.md>) | Gemini models | text, image, video, audio |
| TypeSafe | [TypeSafe System One API](<query_systemone_models.md>) | OpenJev (Qwen3.5 4B) | text |

For per-model input types, see [Detailed list of models supported by Databricks Foundation Model APIs](<supported_models/_index.md>).

## Additional resources

- [Unified APIs](<query_model_services.md>)
