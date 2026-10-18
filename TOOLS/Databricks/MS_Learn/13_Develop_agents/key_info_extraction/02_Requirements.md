---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/key_info_extraction/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Information Extraction (legacy) - Requirements

[← What is Information Extraction?](<01_What_is_Information_Extraction.md>) · [Step 1: Configure your agent →](<03_Step_1_Configure_your_agent.md>) · section 2/8 of [Use Information Extraction (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to extract information from a large volume of unlabeled or labeled text documents using Information Extraction.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A workspace that includes the following:
  - [Serverless compute](<../../18_Compute/serverless.md>) available (enabled by default in workspaces with Unity Catalog in a [supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure)).
  - Unity Catalog enabled. See [Enable a workspace for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>).
  - Access to foundation models in Unity Catalog through the `system.ai` schema.
  - Access to a [serverless usage policy](<../../25_Administration/budget_policies.md>) with a nonzero budget.
- A workspace in one of the [supported regions](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#ai-ml-azure).
- Ability to use the [`ai_query` SQL function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query#requirement).
- Files that you want to extract data from. The files must be in a Unity Catalog volume or table.
  - If you want to use PDFs, convert them to a Unity Catalog table first. See [Use PDFs in Information Extraction](#pdf).
  - To build your agent, you need at least 1 unlabeled document in your Unity Catalog volume or 1 row in your table.

## Create an information extraction agent

Go to ![Agents icon.](<../../_media/usersparkleicon_196f77_22ed8d.svg>) **Agents** in the left navigation pane of your workspace. From the **Information Extraction** tile, click **Build**.
