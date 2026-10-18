---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/02_AI_Function"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - AI Function

[← Source and output](<01_Source_and_output.md>) · [Transformations - Aggregate →](<03_Transformations_Aggregate.md>) · section 2/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Runs a built-in AI operation on your data. In the configuration pane, open **Select a function** and select one of the functions in the following table. Each function exposes options in the pane for inputs (for example, columns, prompts, labels, or languages) and outputs.

| Function | Description |
| --- | --- |
| `ai_analyze_sentiment` | Performs sentiment analysis on input text. |
| `ai_classify` | Classifies text or parsed documents using labels you provide. |
| `ai_extract` | Extracts structured data from text or parsed documents using fields you define. |
| `ai_fix_grammar` | Corrects grammatical errors in text. |
| `ai_forecast` | Forecasts time series data up to a horizon and frequency you specify. `ai_forecast` is a table-valued function that processes the entire input table. |
| `ai_gen` | Answers a user-provided prompt against the input. |
| `ai_mask` | Masks specified entities in text (for example, for de-identification). |
| `ai_parse_document` | Extracts text, tables, and layout from unstructured documents. |
| `ai_prep_search` | Transforms parsed document output into search-ready chunks for vector search and retrieval-augmented generation (RAG) pipelines. |
| `ai_query` | Answers a prompt using any supported foundation model, for general-purpose task and model flexibility. |
| `ai_similarity` | Compares two strings and returns a semantic similarity score. |
| `ai_summarize` | Generates a summary of text. |
| `ai_translate` | Translates text into a target language you specify. |

For details about each function, see [Transform unstructured data using AI Functions](<../../13_Develop_agents/ai_functions/_index.md>).
