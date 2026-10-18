---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_search/05_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks AI Search - Requirements

[← How to set up AI Search](<04_How_to_set_up_AI_Search.md>) · [Data protection and authentication →](<06_Data_protection_and_authentication.md>) · section 5/8 of [Databricks AI Search](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Databricks AI Search (formerly Vector Search) is a vector search engine built into the Data + AI Platform, powering RAG, recommender, and semantic search apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search](https://learn.microsoft.com/en-us/azure/databricks/ai-search/ai-search); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Unity Catalog enabled workspace.
- Serverless compute enabled. For instructions, see [Connect to serverless compute](<../../18_Compute/serverless.md>).
- For [standard endpoints](#endpoint-options), the source table must use a change data feed. See [Use change data feed on Azure Databricks](<../../21_Tables/change_data_feed/_index.md>). Tables with [row tracking](<../../21_Tables/row_tracking.md>) enabled use a change data feed automatically, without requiring manual configuration. This applies to Delta Lake tables and managed tables using Iceberg v3 or above.
- To create an AI Search index, you must have CREATE TABLE privileges on the catalog schema where the index will be created.

Permission to create and manage AI Search endpoints is configured using access control lists. See [AI Search endpoint ACLs](<../../26_Security_compliance/access_control/_index.md>).
