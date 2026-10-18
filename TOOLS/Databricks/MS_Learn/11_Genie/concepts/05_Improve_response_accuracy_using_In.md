---
id: "TOOLS/Databricks/MS_Learn/11_Genie/concepts/05_Improve_response_accuracy_using_In"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agents concepts - Improve response accuracy using Inspect

[← How Genie Agents generates a response](<04_How_Genie_Agents_generates_a_respo.md>) · [Agent mode →](<06_Agent_mode.md>) · section 5/8 of [Genie Agents concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Genie Agents turn natural-language questions into SQL and return results governed by each user's own Unity Catalog permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Inspect uses advanced reasoning to review and improve the accuracy of Genie's generated SQL queries. When you enable Inspect for a response, Genie:

1. Reviews the initially generated SQL query.
2. Authors smaller SQL statements to verify specific aspects of the query, such as:
   - Confirming the correct filter values are included.
   - Validating date range logic, such as trailing 7-day windows.
   - Checking join conditions and aggregations.
3. Identifies gaps or potential issues in the original query.
4. If issues are identified, generates an improved SQL query that resolves them.
5. Performs a final comparison between the original and improved queries.
6. Returns the query that most accurately answers your question.

Use Inspect when you want additional confidence in query accuracy, especially for complex queries involving filters, date ranges, or multiple tables.
