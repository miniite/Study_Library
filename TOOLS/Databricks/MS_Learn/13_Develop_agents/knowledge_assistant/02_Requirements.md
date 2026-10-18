---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/knowledge_assistant/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Knowledge Assistant to create a high-quality chatbot over your documents - Requirements

[← What is Knowledge Assistant?](<01_What_is_Knowledge_Assistant.md>) · [Step 1: Configure your agent →](<03_Step_1_Configure_your_agent.md>) · section 2/9 of [Use Knowledge Assistant to create a high-quality chatbot over your documents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Learn how to create a custom AI chatbot on your documents using Knowledge Assistant.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/knowledge-assistant); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A workspace that includes the following:
  - [Serverless compute](<../../18_Compute/serverless.md>) available (enabled by default in workspaces with Unity Catalog).
  - Unity Catalog enabled. See [Enable a workspace for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>).
  - Access to [Model Serving](<../../15_Machine_learning/model_serving/_index.md>).
  - Access to a [serverless usage policy](<../../25_Administration/budget_policies.md>) with a nonzero budget.
- A workspace in one of the [supported regions](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#ai-and-machine-learning-features-availability).
- You must have input data ready to use. You can choose from the following:
  - Files in a Unity Catalog volume or volume directory. Supported file types are txt, pdf, md, ppt/pptx, and doc/docx.
  - A Unity Catalog table with a file column. See [Step 1: Configure your agent](#step-1-configure-your-agent) for schema requirements and configuration details.
  - An AI Search index that uses one of the following embedding models: `databricks-gte-large-en`, `databricks-bge-large-en`, or `databricks-qwen3-embedding-0-6b`. See [Create an AI Search index](<../create_ai_search/_index.md>).

## Create a knowledge assistant agent

Go to ![Agents icon.](<../../_media/usersparkleicon_196f77_22ed8d.svg>) **Agents** in the left navigation pane of your workspace. Click **Create Agent**, and select **Knowledge Assistant**.
