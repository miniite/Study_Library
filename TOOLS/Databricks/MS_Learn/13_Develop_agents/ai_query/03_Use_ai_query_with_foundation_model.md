---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_query/03_Use_ai_query_with_foundation_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-query"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use ai_query - Use `ai_query` with foundation models

[← Supported models](<02_Supported_models.md>) · [Use `ai_query` with traditional ML models →](<04_Use_ai_query_with_traditional_ML_m.md>) · section 3/4 of [Use ai_query](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to use ai\_query, the general-purpose AI Function that queries any supported model directly from SQL or Python on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-query](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-query); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example demonstrates how to use `ai_query` with a foundation model hosted by Azure Databricks.

- See [`ai_query` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query) for syntax details and parameters.
- See  [Multimodal inputs](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query#multimodal) for multimodal input query examples.
- See  [Examples for advanced scenarios](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query#advanced) for guidance on how to configure parameters for advanced use cases such as:
  - [Handle errors using `failOnError`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query#errors)
  - [Structured outputs on Azure Databricks](<../../12_Unity_Gateway/structured_outputs.md>) for how to specify structured output for your query responses.

### SQL

```sql
SELECT text, ai_query(
    "system.ai.gpt-oss-120b",
    "Summarize the given text comprehensively, covering key points and main ideas concisely while retaining relevant details and examples. Ensure clarity and accuracy without unnecessary repetition or omissions: " || text
) AS summary
FROM uc_catalog.schema.table;
```

### Python

```python
df_out = df.selectExpr(
  "ai_query('system.ai.gpt-oss-120b', CONCAT('Please provide a summary of the following text: ', text), modelParameters => named_struct('max_tokens', 100, 'temperature', 0.7)) as summary"
)
df_out.write.mode("overwrite").saveAsTable('output_table')
```

### Example notebook: Batch inference and structured data extraction

The following example notebook demonstrates how to perform basic structured data extraction using `ai_query` to transform raw, unstructured data into organized, usable information through automated extraction techniques. This notebook also shows how to leverage Agent Evaluation to evaluate the accuracy using ground truth data.

#### Batch inference and structured data extraction notebook

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/simple_structured_data_extraction_ai_query.html)
