---
id: "TOOLS/Databricks/MS_Learn/11_Genie/tune_quality/07_Build_a_knowledge_store_Define_joi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune Genie Agent quality - Build a knowledge store - Define join relationships

[← Build a knowledge store - Manage prompt matching](<06_Build_a_knowledge_store_Manage_pro.md>) · [Build a knowledge store - Define SQL expressions →](<08_Build_a_knowledge_store_Define_SQL.md>) · section 7/10 of [Tune Genie Agent quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Improve Genie Agent accuracy with example SQL queries, Unity Catalog functions, plain-text instructions, and knowledge store snippets (100 instructions plus 200 knowledge store snippets per agent).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Help Genie create accurate `JOIN` statements by defining table relationships:

1. Click **Configure > Examples**.
2. Click **Add** > **Joins**.
3. Select left and right tables from the drop-down menus.
4. Enter a **Join condition** (for example, `accounts.id = opportunity.accountid`)
   - For more complicated join conditions, click **Use SQL expression** and then record the join condition as a SQL expression.
5. Select a **Relationship Type**:
   - **Many to one**: Multiple left rows map to one right row
   - **One to many**: One left row maps to multiple right rows
   - **One to one**: One left row maps to at most one right row

![Join instructions showing one identified join relationship](<../../_media/joins_b5e4cf_e69441.png>)

Note

When multiple joins exist between the same tables or self-joins are used, Genie automatically generates aliases for the right-hand table to avoid ambiguity.
