---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_inference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-inference/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy models for batch inference and prediction

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-inference/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about what Databricks offers for performing batch model inference.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-inference/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-inference/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes what Databricks recommends for batch inference.

For real-time model serving on Azure Databricks, see [Deploy models using Model Serving](<model_serving/_index.md>).

## AI Functions for batch inference

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

AI Functions are built-in functions that you can use to apply AI on your data that is stored on Databricks. You can run batch inference using [task-specific AI functions](<../13_Develop_agents/ai_functions/_index.md>) or the general purpose function, `ai_query`.

The following is an example of batch inference using the task-specific AI function, `ai_translate`. If you want perform batch inference on an entire table, you can remove the `limit 500` from your query.

```sql
SELECT
writer_summary,
  ai_translate(writer_summary, "cn") as cn_translation
from user.batch.news_summaries
limit 500
;
```

Alternatively, you can use the general purpose function, `ai_query` to perform batch inference.

- See which [model types and the associated models](<../13_Develop_agents/ai_query/02_Supported_models.md#supported-models>) that `ai_query` supports.
- See [Deploy batch inference pipelines](<batch_inference_pipelines/_index.md>).
