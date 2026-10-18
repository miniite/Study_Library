---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/deploy_agent/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy an agent for AI applications (Model Serving) - Requirements

[← overview](<_index.md>) · [Deploy agents using `deploy()` →](<02_Deploy_agents_using_deploy.md>) · section 1/5 of [Deploy an agent for AI applications (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to deploy an agent for your AI application on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### MLflow 3

- [Register your agent in Unity Catalog](<../log_agent/_index.md>).
- Install MLflow 3.1.3 or above to deploy agents using the `deploy()` API from `databricks.agents`.
- Deploying agents from outside a Databricks notebook requires `databricks-agents` SDK version 1.1.0 or above.

Install the prerequisites:

```python
# Install prerequisites
%pip install mlflow>=3.1.3 databricks-agents>=1.1.0

# Restart Python to make sure the new packages are picked up
dbutils.library.restartPython()
```

### MLflow 2.x

Important

Databricks recommends using MLflow 3 to deploy agents, as some MLflow 2 logging functionality will be deprecated. See [detailed deployment actions](#detailed-deployment).

- [Register your agent in Unity Catalog](<../log_agent/_index.md>).
- Install MLflow 2.13.1 or above to deploy agents using the `deploy()` API from `databricks.agents`.
- Deploying agents from outside a Databricks notebook requires `databricks-agents` SDK version 0.12.0 or above.

Install the prerequisites:

```python
# Install prerequisites
%pip install mlflow>=2.13.1 databricks-agents>=0.12.0

# Restart Python to make sure the new packages are picked up
dbutils.library.restartPython()
```
