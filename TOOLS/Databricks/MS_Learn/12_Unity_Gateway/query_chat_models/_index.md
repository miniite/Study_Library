---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/query_chat_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-chat-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query a chat model

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-chat-models)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to write query requests for general purpose and chat foundation models served by Unity Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-chat-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-chat-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this article, you learn how to write query requests for foundation models that are optimized for chat and general purpose tasks and served by [Unity Gateway](<../../28_AI_governance/ai_gateway.md>).

Tip

[Genie Code](<../../11_Genie/genie_code.md>) can do this for you. Try this example prompt:

```
Query the databricks-claude-sonnet-4-5 chat model using the OpenAI client. Send a system prompt and a user question, and print the response.
```

The examples in this article apply to querying foundation models that are made available using either:

- [Foundation Models APIs](<../foundation_model_apis.md>) which are referred to as **Databricks-hosted foundation models**.
- [External models](<../external_models/_index.md>) which are referred to as **foundation models hosted outside of Databricks**.

## Sections (read in order)

1. [Requirements + Query examples](<01_Requirements_Query_examples.md>)
2. [Supported models](<02_Supported_models.md>)
