---
id: "TOOLS/Databricks/MS_Learn/11_Genie/set_up/03_Create_a_Genie_Agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage a Genie Agent - Create a Genie Agent

[← Required permissions](<02_Required_permissions.md>) · [Review query suggestions →](<04_Review_query_suggestions.md>) · section 3/9 of [Create and manage a Genie Agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Create, share, and manage a Genie Agent in Azure Databricks. Each agent supports up to 50 Unity Catalog tables, views, or metric views and 200,000 conversations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/set-up); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a Genie Agent:

1. Click **Genie Agents** in the sidebar.
2. Click **New** in the upper-right corner of the screen.
3. Choose the data sources that you want to include in your Genie Agent. Then, click **Create**.

![The connect data dialog with data sources selected.](<../../_media/connect_data_c9dcf3_44384a.png>)

### Set up an agent with Genie Code

When you create an agent, [Genie Code](<../genie_code.md>) launches automatically. It reads your data and suggests context that helps Genie answer questions accurately, such as descriptions of your tables and example queries. Review the suggestions and accept the ones you want to keep. To fill a specific gap, describe the context you want Genie Code to add.

Tip

Tell [Genie Code](<../genie_code.md>) to do this for you:

```
Create a Genie agent for our sales team that answers questions about weekly revenue, units sold, and returns by store and region. Use the sales and store tables in the retail catalog.
```

You can also ask Genie Code to create an agent for you when you don't yet know which tables to use. Describe your business domain, the questions you want the agent to answer, and the data it should use. Genie Code identifies relevant data, confirms the sources with you, and builds the agent with that same starting context.

Before sharing the agent with users, Databricks recommends adding example SQL queries, instructions, and knowledge store configurations to improve response accuracy. See [Tune Genie Agent quality](<../tune_quality/_index.md>).
