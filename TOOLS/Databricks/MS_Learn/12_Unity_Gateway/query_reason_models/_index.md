---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/query_reason_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-reason-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query reasoning models

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-reason-models)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to write query requests for foundation models optimized for reasoning tasks served by Unity Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-reason-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-reason-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this article, you learn how to write query requests for foundation models optimized for reasoning tasks, and served by [Unity Gateway](<../../28_AI_governance/ai_gateway.md>).

Tip

[Genie Code](<../../11_Genie/genie_code.md>) can do this for you. Try this example prompt:

```
Query the databricks-claude-sonnet-4-5 model using the OpenAI client with extended thinking enabled (budget_tokens set to 10240). Send a reasoning question and print both the thinking summary and the final answer.
```

Databricks Foundation Model API provides a unified API to interact with all Foundation Models, including reasoning models. Reasoning gives foundation models enhanced capabilities to tackle complex tasks. Some models also provide transparency by revealing their step-by-step thought process before delivering a final answer.

## Sections (read in order)

1. [Types of reasoning models](<01_Types_of_reasoning_models.md>)
2. [Query examples](<02_Query_examples.md>)
3. [Manage reasoning across multiple turns](<03_Manage_reasoning_across_multiple_t.md>)
