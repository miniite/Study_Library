---
id: "TOOLS/Databricks/MS_Learn/11_Genie/set_up/05_Manage_data_objects"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage a Genie Agent - Manage data objects

[← Review query suggestions](<04_Review_query_suggestions.md>) · [Configure settings →](<06_Configure_settings.md>) · section 5/9 of [Create and manage a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Create, share, and manage a Genie Agent in Azure Databricks. Each agent supports up to 50 Unity Catalog tables, views, or metric views and 200,000 conversations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To manage which data objects are included in a Genie Agent, click **Configure** > **Data**. Click the **Add** button to add more tables. Click the ![Trash icon.](<../../_media/trashicon_c528d4_c7b671.svg>) to the right of the table name to remove a table from the agent.

To view details about a data object, click the object name. The data object view shows two tabs:

- **Overview**: Shows the columns in the data object, including column names, data types, and descriptions.
- **Sample data**: Shows sample data from the table to help you understand the context and content of the data.

Note

A Genie Agent uses only the data sources explicitly attached under its **Sources**. Genie does not query tables or Unity Catalog functions that are not attached, even if the agent's instructions or metadata reference them. Access to the attached sources is still governed by each user's Unity Catalog permissions.
