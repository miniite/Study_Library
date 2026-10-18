---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_llm/05_Optional_Optimize_your_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Custom LLM to create an AI agent for text (legacy) - (Optional) Optimize your agent

[← Step 2: Build and improve your agent](<04_Step_2_Build_and_improve_your_agen.md>) · [Manage permissions →](<06_Manage_permissions.md>) · section 5/8 of [Use Custom LLM to create an AI agent for text (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to create a specialized LLM for custom text generation using Custom LLM.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Custom LLM can help optimize your agent for cost. Databricks recommends at least 100 inputs (either 100 rows in your Unity Catalog table or 100 manually-provided examples) to optimize your agent. When you add more inputs, the knowledge base that the agent can learn from increases, which improves agent quality and its response accuracy.

When you optimize your agent, Databricks compares multiple different optimization strategies to build and deploy an optimized agent. These strategies include Foundation Model Fine-tuning which uses [Databricks Geos](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos).

To optimize your agent:

1. Click **Optimize**.
2. Click **Start optimization**.

   Optimization can take a few hours. Making changes to your currently active agent is blocked when optimization is in progress.
3. When optimization completes, review a comparison of your currently active agent and the agent optimized for cost.
4. After you review these results, select the best model under **Deploy best model to an endpoint** and click **Deploy**.

## Step 4: Use your agent

Try out your agent in workflows across Databricks.

To start using your agent, click **Use**. You have the following options:

- Click **Try in SQL** to open the SQL editor and use [`ai_query`](<../ai_query/_index.md>) to send requests to your new Custom LLM agent.
- Click **Create pipeline** to deploy a pipeline that runs at scheduled intervals to use your agent on new data. See [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>) for more information about pipelines.
- Click **Open in Playground** to test out your agent in a chat environment with [AI Playground](<../ai_playground.md>).
