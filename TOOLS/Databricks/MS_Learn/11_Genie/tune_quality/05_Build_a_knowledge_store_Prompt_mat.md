---
id: "TOOLS/Databricks/MS_Learn/11_Genie/tune_quality/05_Build_a_knowledge_store_Prompt_mat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune Genie Agent quality - Build a knowledge store - Prompt matching overview

[← Build a knowledge store - Manage knowledge store metadata](<04_Build_a_knowledge_store_Manage_kno.md>) · [Build a knowledge store - Manage prompt matching →](<06_Build_a_knowledge_store_Manage_pro.md>) · section 5/10 of [Tune Genie Agent quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Improve Genie Agent accuracy with example SQL queries, Unity Catalog functions, plain-text instructions, and knowledge store snippets (100 instructions plus 200 knowledge store snippets per agent).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Prompt matching allows Genie to match columns and values that are most relevant to the user's question, and correct spelling issues in user prompts. This improves Genie's accuracy and helps generate more reliable SQL queries.

When a user asks a question in Genie, the phrasing is often conversational and can include errors such as misspellings. In these cases, the values in the prompt might not match the structure or values in the data. This can cause Genie to misinterpret the question and generate incorrect SQL.

#### Example

Review the following example:

> "Show me car sales in Florida for Q1."

If the data uses state abbreviations (such as `FL`), and Genie cannot access the values for that column, Genie might generate SQL that includes `ILIKE '%Florida%'`, which returns no results.

Enabling entity matching on the `state` column allows Genie to access representative values. With this context, Genie can recognize that `FL` corresponds to "Florida" and generate more accurate SQL.

| Without entity matching | With entity matching |
| --- | --- |
| `WHERE state ILIKE '%Florida%'` | `WHERE state = 'FL'` |

#### Prompt matching components

- **Format assistance**: Format assistance provides representative values for all eligible columns, helping Genie understand data types and formatting patterns. Representative values for prompt matching are generated using the author's data permissions. These values become part of the agent's shared context and help Genie interpret user prompts more accurately for everyone using the agent.
- **Entity matching**: Entity matching provides curated lists of distinct values for up to 120 columns where users are likely to reference specific entries, such as states and product categories. This helps Genie match user terminology to actual data values. Each column can include up to 1,024 distinct values, each up to 127 characters in length. Entity matching data is stored in your workspace's storage bucket.

Genie automatically provides format assistance and entity matching for eligible columns as you add tables to the agent. Row filters and column masks affect which data is eligible for prompt matching:

- **Row filter**: Genie excludes the entire table from prompt matching.
- **Column mask**: Genie excludes only the masked columns from prompt matching. The rest of the table remains eligible.
