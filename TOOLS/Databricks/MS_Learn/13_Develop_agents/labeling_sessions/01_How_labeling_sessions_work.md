---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/labeling_sessions/01_How_labeling_sessions_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage labeling sessions - How labeling sessions work

[← overview](<_index.md>) · [Create labeling sessions →](<02_Create_labeling_sessions.md>) · section 1/8 of [Create and manage labeling sessions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - MLflow labeling sessions organize a set of traces for domain experts to review in the Review App, so you can collect expert feedback and curate evaluation datasets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/concepts/labeling-sessions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A labeling session acts as a container for traces and their associated labels, enabling systematic feedback collection that can drive evaluation and improvement workflows. When you create a labeling session, you define:

- Name: A descriptive identifier for the session.
- Assigned users: Domain experts who will provide labels.
- Agent: (Optional) The agent to generate responses if needed.
- Labeling schemas: The questions and format for feedback collection. You can use built-in schemas (`EXPECTED_FACTS`, `EXPECTED_RESPONSE`, `GUIDELINES`) or create custom ones. See [Create and manage labeling schemas](<../labeling_schemas/_index.md>) for detailed information on creating and using schemas.
- Multi-turn chat: Whether to support conversation-style labeling.

Note

The optional **Agent** field connects a labeling session to the Review App's [Chat UI](<../live_app_testing.md>) for interactive testing. The Chat UI requires an agent deployed to a [Model Serving endpoint](<../author_agent_model_serving/_index.md>) and does not currently support agents deployed on [Databricks Apps](<../author_agent/_index.md>). Reviewing and labeling existing traces works regardless of how your agent is deployed.

For details of the LabelingSession API, see [`mlflow.genai.LabelingSession`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.LabelingSession).

The examples on this page access traces stored in Unity Catalog. Configure a SQL warehouse before you run them:

```python
import os

os.environ["MLFLOW_TRACING_SQL_WAREHOUSE_ID"] = "<SQL_WAREHOUSE_ID>"
```
