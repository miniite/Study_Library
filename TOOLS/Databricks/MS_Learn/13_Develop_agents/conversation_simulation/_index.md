---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/conversation_simulation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/conversation-simulation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Conversation simulation

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/conversation-simulation)

<!-- explainer:start -->
> **From Microsoft Learn** - Generate synthetic multi-turn conversations in MLflow to test conversational agents using scenarios defined with goals and personas, then evaluate conversation quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/conversation-simulation](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/conversation-simulation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Conversation simulation enables you to generate synthetic multi-turn conversations for testing your conversational agents. Instead of manually creating test conversations or waiting for production data, you can define test scenarios and let MLflow automatically simulate realistic user interactions.

Note

Conversation simulation is [experimental](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). The API and behavior might change in future releases.

## Sections (read in order)

1. [Prerequisites + Why simulate conversations?](<01_Prerequisites_Why_simulate_convers.md>)
2. [Quick start](<02_Quick_start.md>)
3. [Defining test cases](<03_Defining_test_cases.md>)
4. [Generate test cases from existing conversations](<04_Generate_test_cases_from_existing.md>)
5. [Agent function interface](<05_Agent_function_interface.md>)
6. [Configuration options](<06_Configuration_options.md>)
