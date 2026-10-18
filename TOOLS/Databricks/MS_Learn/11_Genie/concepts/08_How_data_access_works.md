---
id: "TOOLS/Databricks/MS_Learn/11_Genie/concepts/08_How_data_access_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Genie Agents concepts - How data access works

[← Choose the right mode](<07_Choose_the_right_mode.md>) · [overview ↑](<_index.md>) · section 8/8 of [Genie Agents concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Genie Agents turn natural-language questions into SQL and return results governed by each user's own Unity Catalog permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Genie Agent uses two separate credentials to answer a question:

- **Compute access**: The generated SQL query runs on the SQL warehouse using the compute credentials embedded by the agent author. End users do not need direct warehouse permissions.
- **Data access**: Unity Catalog evaluates data access as the end user's own identity, not the author's. Each user sees only the data they are authorized to access, and each query is attributed to the end user in [query history](<../../09_Data_warehousing/query_history.md>) and the [agent's monitoring page](<../monitor/_index.md>).

Any question about data a user cannot access returns an empty response.

This means:

- You do not need to grant users direct warehouse permissions.
- Row filters and column masks defined in Unity Catalog are automatically enforced per user.
- To implement per-user data filtering, apply row-level security to the underlying tables in Unity Catalog. See [Row filters and column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>).

For information about setting up user permissions for a Genie Agent, see [Share a Genie Agent](<../set_up/_index.md>). For privacy and security FAQs, see  [Data sent to the models](<../databricks_ai_trust/_index.md>).

## Additional resources

- To create a Genie Agent and configure data and settings, see [Create and manage a Genie Agent](<../set_up/_index.md>).
- To add instructions, example queries, and a knowledge store to improve response quality, see [Tune Genie Agent quality](<../tune_quality/_index.md>).
- To ask questions and explore data as a business user, see [Use a Genie Agent to explore business data](<../talk_to_genie/_index.md>).
- To integrate Genie into applications and agent frameworks, see [Use the Genie Agents API](<../conversation_api/_index.md>).
- To understand Genie pricing and set budgets to monitor and control spend, see [Manage budgets and cost controls for Genie](<../budgets/_index.md>).
