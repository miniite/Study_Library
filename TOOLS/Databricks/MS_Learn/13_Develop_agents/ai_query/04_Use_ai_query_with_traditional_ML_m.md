---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_query/04_Use_ai_query_with_traditional_ML_m"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-query"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use ai_query - Use `ai_query` with traditional ML models

[← Use `ai_query` with foundation models](<03_Use_ai_query_with_foundation_model.md>) · [overview ↑](<_index.md>) · section 4/4 of [Use ai_query](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to use ai\_query, the general-purpose AI Function that queries any supported model directly from SQL or Python on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-query](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-query); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`ai_query` supports traditional ML models, including fully custom ones. These models must be deployed on Model Serving endpoints. For syntax details and parameters, see [`ai_query` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query).

```sql
SELECT text, ai_query(
  endpoint => "spam-classification",
  request => named_struct(
    "timestamp", timestamp,
    "sender", from_number,
    "text", text),
  returnType => "BOOLEAN") AS is_spam
FROM catalog.schema.inbox_messages
LIMIT 10
```

### Example notebook: Batch inference using BERT for named entity recognition

The following notebook shows a traditional ML model batch inference example using BERT.

#### Batch inference using BERT for named entity recognition notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/bert-batch-inference-ai-query.html)
