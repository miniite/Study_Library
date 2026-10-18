---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/express_deployments/01_What_are_express_deployments_Stand"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/express-deployments"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Express deployments for model serving endpoints - What are express deployments? + Standard vs express deployments

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/4 of [Express deployments for model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to use express deployments to speed up the model serving deployment process.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/express-deployments](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/express-deployments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## What are express deployments?

Express deployments package and stage model artifacts in serverless notebook environments during model registration. This speeds up endpoint deployment and keeps the training and serving environments consistent.

In non-express deployments, model artifacts and environments are packaged into containers at deployment time, so the serving environment may not match the one used during model training.

The following table compares a standard deployment and an express deployment.

| Aspect | Standard deployment | Express deployment |
| --- | --- | --- |
| When the environment is built | A container image is built at deployment time. | Artifacts and the environment are packaged when you register the model. |
| Training and serving environment | The serving environment might not match the training environment. | The serving environment is identical to the notebook environment you registered from. |
| Deployment speed | Slower. The deployment waits for a container image build. | Faster. The deployment skips the container image build. |
| Registration speed | Standard. | Adds seconds to a minute for packaging, depending on model and environment size. |
| Deployment event log | Shows container image creation events. | Does not show container image creation events. |

Express deployments move the one-time packaging work to model registration, which adds seconds to a minute to a `register_model` call, depending on model and environment size. In exchange, **deployment is significantly faster**: it skips the container image build entirely. That build is also a common source of deployment failures (dependency resolution, image build errors), so skipping it removes a whole class of problems. The deployment event log for an express model contains no container build events.
