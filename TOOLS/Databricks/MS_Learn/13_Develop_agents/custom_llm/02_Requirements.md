---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_llm/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Custom LLM to create an AI agent for text (legacy) - Requirements

[← What can you do with Custom LLM?](<01_What_can_you_do_with_Custom_LLM.md>) · [Step 1: Configure your agent →](<03_Step_1_Configure_your_agent.md>) · section 2/8 of [Use Custom LLM to create an AI agent for text (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to create a specialized LLM for custom text generation using Custom LLM.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A workspace that includes the following:
  - [Serverless compute](<../../18_Compute/serverless.md>) available (enabled by default in workspaces with Unity Catalog in a [supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure).
  - Unity Catalog enabled. See [Enable a workspace for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>).
  - Access to [Model Serving](<../../15_Machine_learning/model_serving/_index.md>).
  - Access to foundation models in Unity Catalog through the `system.ai` schema.
  - Access to a [serverless usage policy](<../../25_Administration/budget_policies.md>) with a nonzero budget.
- A workspace in one of the [supported regions](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#ai-ml-azure).
- Ability to use the [`ai_query` SQL function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query#requirement).
- You must have input data ready to use. You can choose to provide either:
  - A Unity Catalog table. The table name cannot contain any special characters (such as `-`).
    - If you want to use PDFs, convert them to a Unity Catalog table. See [Use PDFs in Custom LLM](#pdf).
  - At least 3 example inputs and outputs. If you choose this option, you'll need to specify a Unity Catalog schema destination path for the agent, and you must have CREATE REGISTERED MODEL and CREATE TABLE permissions to this schema.
- If you want to optimize your agent, you need at least 100 inputs (either 100 rows in a Unity Catalog table or 100 manually-provided examples).

## Create a custom LLM agent​

Go to ![Agents icon.](<../../_media/usersparkleicon_196f77_22ed8d.svg>) **Agents** in the left navigation pane of your workspace. From the **Custom LLM** tile, click **Build**.
