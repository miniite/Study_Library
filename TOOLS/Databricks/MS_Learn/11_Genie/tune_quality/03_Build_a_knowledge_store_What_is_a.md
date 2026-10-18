---
id: "TOOLS/Databricks/MS_Learn/11_Genie/tune_quality/03_Build_a_knowledge_store_What_is_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune Genie Agent quality - Build a knowledge store - What is a knowledge store?

[← Build a knowledge store](<02_Build_a_knowledge_store.md>) · [Build a knowledge store - Manage knowledge store metadata →](<04_Build_a_knowledge_store_Manage_kno.md>) · section 3/10 of [Tune Genie Agent quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Improve Genie Agent accuracy with example SQL queries, Unity Catalog functions, plain-text instructions, and knowledge store snippets (100 instructions plus 200 knowledge store snippets per agent).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A knowledge store is a collection of curated semantic definitions that enhances Genie's understanding of your data and improves response accuracy.

The knowledge store consists of:

- **Agent-level metadata customization**: Agent-specific descriptions for tables, columns, and business terms and synonyms.
- **Agent-level data customization**: Simplified, focused datasets without changing the underlying Unity Catalog tables.
- **Prompt matching**: Examples that help Genie match values that are most relevant to the user's question and correct spelling issues in user prompts. This includes [format assistance](#manage-format-assistance) and [entity matching](#configure-entity-matching).
- **Join relationships**: Defined table relationships for accurate `JOIN` statements.
- **SQL expressions**: Structured definitions of measures, filters, and dimensions that capture business logic.

Note

Each Genie Agent supports a maximum of 200 knowledge store snippets. Table descriptions, join relationships, and SQL expressions (measures, filters, and dimensions) count toward this limit. Text instructions, example SQL queries, SQL functions, column descriptions, and prompt matching settings do not count toward this limit.

All knowledge store configurations are scoped to your Genie Agent and do not affect Unity Catalog metadata or other Azure Databricks assets.
