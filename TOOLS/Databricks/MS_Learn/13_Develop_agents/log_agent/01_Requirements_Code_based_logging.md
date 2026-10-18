---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/log_agent/01_Requirements_Code_based_logging"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log and register agents (Model Serving) - Requirements + Code-based logging

[← overview](<_index.md>) · [Infer Model Signature during logging →](<02_Infer_Model_Signature_during_loggi.md>) · section 1/4 of [Log and register agents (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to create, parameterize, and log AI application agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

[Create an agent](<../agents.md>) before logging it.

Databricks recommends installing the latest version of the `databricks-sdk`.

```python
% pip install databricks-sdk
```

Databricks recommends using MLflow's [Models from Code functionality](https://mlflow.org/docs/latest/model/models-from-code) when logging agents.

In this approach, the agent's code is captured as a Python file, and the Python environment is captured as a list of packages. When the agent is deployed, the Python environment is restored, and the agent's code is run to load the agent into memory so it can be invoked when the endpoint is called.

You can couple this approach with the use of pre-deployment validation APIs like [mlflow.models.predict()](https://www.mlflow.org/docs/latest/models#validate-models-before-deployment) to ensure that the agent runs reliably when deployed for serving.

To see an example of code-based logging, see [ResponsesAgent authoring example notebooks](<../author_agent_model_serving/_index.md>).
