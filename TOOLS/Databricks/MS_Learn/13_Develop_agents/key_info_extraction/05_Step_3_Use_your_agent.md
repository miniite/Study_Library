---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/key_info_extraction/05_Step_3_Use_your_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Information Extraction (legacy) - Step 3: Use your agent

[← Step 2: Improve your agent](<04_Step_2_Improve_your_agent.md>) · [(Optional) Step 4: Evaluate your agent →](<06_Optional_Step_4_Evaluate_your_agen.md>) · section 5/8 of [Use Information Extraction (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to extract information from a large volume of unlabeled or labeled text documents using Information Extraction.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/key-info-extraction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use your agent in workflows across Databricks.

To start using your agent, click **Use**. You can choose to use your agent in several ways:

- **Extract data for all documents**: Click **Start extraction** to open the SQL editor and use `ai_query` to send requests to your new information extraction agent.
- **Create ETL pipeline**: Click **Create pipeline** to deploy a pipeline that runs at scheduled intervals to use your agent on new data. See [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>) for more information about pipelines.
- **Test your agent**: Click **Open in Playground** to try out your Agent in a test environment to see how it works. See [Chat with LLMs and prototype AI apps using AI Playground](<../ai_playground.md>) to learn more about AI Playground.
