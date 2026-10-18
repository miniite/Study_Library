---
id: "TOOLS/Databricks/MS_Learn/11_Genie/tune_quality/09_Build_a_knowledge_store_Knowledge"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune Genie Agent quality - Build a knowledge store - Knowledge mining recommendations

[← Build a knowledge store - Define SQL expressions](<08_Build_a_knowledge_store_Define_SQL.md>) · [Next steps →](<10_Next_steps.md>) · section 9/10 of [Tune Genie Agent quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Improve Genie Agent accuracy with example SQL queries, Unity Catalog functions, plain-text instructions, and knowledge store snippets (100 instructions plus 200 knowledge store snippets per agent).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Knowledge mining helps improve Genie by automatically suggesting updates to the knowledge store, reducing manual curation and improving answer accuracy.

First, Genie analyzes Unity Catalog metadata for the tables and views connected to your agent. Primary and foreign keys defined in your schema are automatically saved as join relationships in the Genie Agent.

![Review knowledge snippets in Genie.](<../../_media/review_knowledge_snippets_4d2bbe_14bab8.png>)

Genie also learns from author interactions in conversations. When an author thumbs-up a response or downloads query results, Genie analyzes the query. It identifies useful logic that can improve accuracy on future questions. Genie might suggest new SQL expressions (measures, filters, or fields) and additional join relationships to add to the knowledge store.

![Give Genie feedback.](<../../_media/give_feedback_eb23ba_da26c4.png>)
