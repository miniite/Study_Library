---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/log_agent/02_Infer_Model_Signature_during_loggi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log and register agents (Model Serving) - Infer Model Signature during logging

[← Requirements + Code-based logging](<01_Requirements_Code_based_logging.md>) · [Code-based logging with LangChain →](<03_Code_based_logging_with_LangChain.md>) · section 2/4 of [Log and register agents (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to create, parameterize, and log AI application agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Databricks recommends authoring an agent using the [ResponsesAgent interface](<../author_agent_model_serving/_index.md>).
If using ResponsesAgent, you can skip this section; MLflow automatically infers a valid signature for your agent.

If not using the `ResponsesAgent` interface, you must use one of the following methods to specify your agent's MLflow [Model Signature](https://mlflow.org/docs/latest/model/signatures) at logging time:

1. Manually define the signature
2. Use MLflow's Model Signature inferencing capabilities to automatically generate the agent's signature based on an input example you provide. This approach is more convenient than manually defining the signature.

The MLflow model signature validates inputs and outputs to ensure the agent interacts correctly with
downstream tools like AI Playground and the review app. It also guides other applications on how to use the agent
effectively.

The [LangChain](#code-log-steps) and [PyFunc](#pyfunc-logging) examples below use Model Signature inferencing.

If you would rather explicitly define a Model Signature yourself at logging time, see [MLflow docs - How to log models with signatures](https://mlflow.org/docs/latest/model/signatures#how-to-log-models-with-signatures).
