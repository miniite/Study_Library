---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_functions/02_Task_specific_AI_functions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform unstructured data using AI Functions - Task-specific AI functions

[← Requirements + Task specific and general-purpose](<01_Requirements_Task_specific_and_gen.md>) · [Use AI Functions in production workflows →](<03_Use_AI_Functions_in_production_wor.md>) · section 2/4 of [Transform unstructured data using AI Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about Azure Databricks AI Functions, built-in SQL functions that allow you to access and serve large language models (LLMs) directly from SQL or Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Task-specific functions are scoped for a certain task so you can automate routine transformations, like entity extraction, translation, and classification. Databricks recommends these functions for getting started because they invoke a state-of-the-art research techniques maintained by Databricks and do not require any customization.

See [Analyze customer reviews using AI Functions](<../ai_functions_example.md>) for an example.

The following functions are grouped by task. Use the SQL and REST API columns to open the reference for each interface. A dash in the REST API column means no dedicated REST API reference is listed.

[Intelligent document processing](<../intelligent_document_processing.md>):

| Function | Description | SQL | REST API |
| --- | --- | --- | --- |
| `ai_parse_document` | Parse structured content (text, tables, figure descriptions) and layout from unstructured documents using state-of-the-art research techniques. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document) | [REST API reference](https://docs.databricks.com/api/ai-functions/v1/ai-parse-document) |
| `ai_extract` | Extract structured fields from documents or text using a schema you define. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_extract) | [REST API reference](https://docs.databricks.com/api/ai-functions/v1/ai-extract) |
| `ai_classify` | Classify input text according to labels you provide using state-of-the-art research techniques. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_classify) | [REST API reference](https://docs.databricks.com/api/ai-functions/v1/ai-classify) |
| `ai_prep_search` (Beta) | Transform parsed documents or plain text and markdown into search-ready chunks optimized for AI Search and RAG pipelines. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_prep_search) | — |
| `ai_search` (Beta) | Retrieve ranked, deduplicated documents and a grounded answer for a natural-language query over one or more knowledge sources. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_search) | — |
| `ai_enrich` (Beta) | Generate new columns for each row from a schema you define, optionally grounded in AI Search indexes or web search. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_enrich) | — |

Transform text:

| Function | Description | SQL | REST API |
| --- | --- | --- | --- |
| `ai_fix_grammar` | Correct grammatical errors in text using a state-of-the-art AI model. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_fix_grammar) | — |
| `ai_translate` | Translate text to a specified target language using a state-of-the-art AI model. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_translate) | — |
| `ai_summarize` | Generate a summary of text using SQL and a state-of-the-art AI model. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_summarize) | — |
| `ai_mask` | Mask specified entities in text using a state-of-the-art AI model. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_mask) | — |

Analyze unstructured text:

| Function | Description | SQL | REST API |
| --- | --- | --- | --- |
| `ai_decide` (Beta) | Evaluate questions against text or structured data and return probabilities, choices, or scores. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_decide) | [REST API reference](https://docs.databricks.com/api/ai-functions/v1/ai-decide) |
| `ai_analyze_sentiment` | Perform sentiment analysis on input text using a state-of-the-art AI model. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_analyze_sentiment) | — |
| `ai_similarity` | Compare two strings and compute the semantic similarity score using a state-of-the-art AI model. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_similarity) | — |

Generate content. For custom prompts or a specific model, see [Use `ai_query`](<../ai_query/_index.md>):

| Function | Description | SQL | REST API |
| --- | --- | --- | --- |
| `ai_gen` | Answer a user-provided prompt using a state-of-the-art AI model. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_gen) | — |

Predict outcomes:

| Function | Description | SQL | REST API |
| --- | --- | --- | --- |
| `ai_predict_class` (Beta) | Train a classification model and predict class labels for rows where the target column is `NULL`. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_predict_class) | — |
| `ai_predict_value` (Beta) | Train a regression model and predict numeric values for rows where the target column is `NULL`. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_predict_value) | — |

Forecast time series:

| Function | Description | SQL | REST API |
| --- | --- | --- | --- |
| `ai_forecast` | Forecast data up to a specified horizon. This table-valued function is designed to extrapolate time series data into the future. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_forecast) | — |
| `ai_detect_anomalies` (Beta) | Identify anomalous values in historical time series data and return expected values, prediction bounds, and anomaly scores. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_detect_anomalies) | — |

Analyze metric changes:

| Function | Description | SQL | REST API |
| --- | --- | --- | --- |
| `ai_top_drivers` (Beta) | Rank dimension values that contribute most to a change in a metric between a control group and a test group. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_top_drivers) | — |

Search with [AI Search embeddings](<../ai_search/_index.md>):

| Function | Description | SQL | REST API |
| --- | --- | --- | --- |
| `vector_search` | Search and query an [AI Search](<../ai_search/_index.md>) index using a state-of-the-art AI model. | [SQL reference](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/vector_search) | [REST API reference](https://docs.databricks.com/api/workspace/vectorsearchindexes/queryindex) |
