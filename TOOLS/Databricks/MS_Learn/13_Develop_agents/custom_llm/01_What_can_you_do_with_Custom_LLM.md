---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_llm/01_What_can_you_do_with_Custom_LLM"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Custom LLM to create an AI agent for text (legacy) - What can you do with Custom LLM?

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/8 of [Use Custom LLM to create an AI agent for text (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to create a specialized LLM for custom text generation using Custom LLM.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/custom-llm); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Custom LLM to generate high-quality results for any domain-specific task, such as summarization, classification, text transformation, and content generation.

Custom LLM is ideal for the following use cases:

- Summarizing the issue and resolution of customer calls.
- Analyzing the sentiment of customer reviews.
- Classifying research papers by topic.
- Generating press releases for new features.

Given high-level instruction and examples, Custom LLM optimizes prompts on behalf of users, automatically infers evaluation criteria, evaluates the system from provided data, and deploys the model as a productionizable endpoint.

Custom LLM leverages automated evaluation capabilities, including MLflow and [Agent Evaluation](<../eval_monitor.md>), to enable rapid assessment of the cost-quality tradeoff for your specific extraction task. This assessment allows you to make informed decisions about the balance between accuracy and resource investment.

Custom LLM uses [default storage](<../../25_Administration/default_storage.md>) to store temporary data transformations, model checkpoints, and internal metadata that power each agent. On agent deletion, all data associated with the agent is removed from default storage.
