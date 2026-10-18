---
id: "TOOLS/Databricks/MS_Learn/11_Genie/concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agents concepts

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - Genie Agents turn natural-language questions into SQL and return results governed by each user's own Unity Catalog permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Genie Agents is an Azure Databricks feature that allows business teams to interact with their data using natural language. Domain experts configure Genie Agents with datasets, sample queries, and text guidelines to help Genie translate business questions into analytical queries. After setup, business users can ask questions and generate visualizations to understand operational data. For additional information about Azure Databricks AI-powered features, see [Databricks AI assistive features](<../databricks_ai.md>).

Note

Genie Agents were formerly known as Genie Spaces.

Genie selects relevant names and descriptions from annotated tables and columns to convert natural language questions to an equivalent SQL query. It responds with the generated query and results table, if possible. If Genie can't generate an answer, it can ask follow-up questions to clarify before providing a response.

## Sections (read in order)

1. [Example use case](<01_Example_use_case.md>)
2. [Key concepts](<02_Key_concepts.md>)
3. [What data can I use?](<03_What_data_can_I_use.md>)
4. [How Genie Agents generates a response](<04_How_Genie_Agents_generates_a_respo.md>)
5. [Improve response accuracy using Inspect](<05_Improve_response_accuracy_using_In.md>)
6. [Agent mode](<06_Agent_mode.md>)
7. [Choose the right mode](<07_Choose_the_right_mode.md>)
8. [How data access works](<08_How_data_access_works.md>)
