---
id: "TOOLS/Databricks/MS_Learn/11_Genie/concepts/04_How_Genie_Agents_generates_a_respo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agents concepts - How Genie Agents generates a response

[← What data can I use?](<03_What_data_can_I_use.md>) · [Improve response accuracy using Inspect →](<05_Improve_response_accuracy_using_In.md>) · section 4/8 of [Genie Agents concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Genie Agents turn natural-language questions into SQL and return results governed by each user's own Unity Catalog permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a user submits a question, Genie parses the request, identifies relevant data sources, and determines how to generate an appropriate response. Details provided by authors, combined with relevant Unity Catalog comments, metadata, and sample values from selected columns, allow Genie to infer both business and technical logic. Genie intelligently filters example SQL queries, table and column metadata, and chat history to select the most relevant context for answering the request.

Genie generates responses using the following components:

| Component | Description |
| --- | --- |
| Unity Catalog table metadata | Table names, descriptions, and defined primary key (PK) and foreign key (FK) relationships. Genie uses this data to convert natural language prompts to SQL. |
| Column names and descriptions | Genie intelligently filters for relevant column names and descriptions. |
| Knowledge store context | Agent-specific metadata that authors add locally, including column values relevant to query generation. Does not alter existing Unity Catalog metadata. See [Build a knowledge store](<../tune_quality/02_Build_a_knowledge_store.md#build-a-knowledge-store>). |
| Example SQL queries | Genie intelligently selects relevant SQL examples from **SQL Queries**. |
| SQL functions | All SQL functions that have been added to the agent. |
| Instructions | Plain-text notes provided as **General instructions**. |
| Prompt and response history | Prompts and responses from the current chat. If necessary, because of set [token limits](<../troubleshooting/_index.md>), the oldest parts of the chat record are excluded. |

Note

Some table details, such as the owner and table size, are not included by default. To access this information, use views from the information schema available for all Unity Catalog catalogs. See [Information schema](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-information-schema).

In most cases, Genie generates a SQL query that runs on the agent's SQL warehouse. Generated queries are always read-only. Retries are handled automatically, and the SQL warehouse handles concurrency and scale. For details about how Genie maintains security and privacy, see [Databricks AI assistive features trust and safety](<../databricks_ai_trust/_index.md>).
