---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/non_conversational_agents"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Non-conversational AI agents using MLflow

**Learn page, split into 10 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents)

<!-- explainer:start -->
> **From Microsoft Learn** - Build non-conversational agents that process structured inputs and provide specific outputs without maintaining conversation state using Custom Agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/generative-ai/non-conversational-agent.html)

**Legacy workflow**: This notebook describes the legacy approach of deploying agents through Model Serving. Databricks recommends deploying agents on Databricks Apps for full control over agent code, server configuration, and deployment workflow. For the recommended approach, see [Run agents on Databricks Apps using the legacy agent server](<../author_agent/_index.md>).

Non-conversational agents process structured inputs to produce specific outputs without maintaining conversation state. Each request is independent and self-contained, making these agents ideal for task-specific operations like document classification, data extraction, batch analysis, and structured question answering.

Unlike conversational agents that manage multi-turn dialogues, non-conversational agents focus on executing well-defined tasks efficiently. This streamlined architecture enables higher throughput for independent requests.

You'll learn how to:

- Create a non-conversational agent
- Implement comprehensive MLflow tracing and observability
- Deploy the agent to Model Serving with automatic trace collection
- Set up production monitoring with MLflow 3 scorers

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Set up the service principal](<02_Set_up_the_service_principal.md>)
3. [Build the non-conversational agent](<03_Build_the_non_conversational_agent.md>)
4. [Log and register the agent](<04_Log_and_register_the_agent.md>)
5. [Evaluate the agent](<05_Evaluate_the_agent.md>)
6. [Deploy to Model Serving](<06_Deploy_to_Model_Serving.md>)
7. [Set up production monitoring with using scorers](<07_Set_up_production_monitoring_with.md>)
8. [Test the deployed agent](<08_Test_the_deployed_agent.md>)
9. [Log user feedback](<09_Log_user_feedback.md>)
10. [Clean up resources](<10_Clean_up_resources.md>)
