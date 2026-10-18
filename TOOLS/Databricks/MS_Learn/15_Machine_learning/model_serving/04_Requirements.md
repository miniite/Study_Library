---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving/04_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy models using Model Serving - Requirements

[← Why use Model Serving?](<03_Why_use_Model_Serving.md>) · [Data protection in Model Serving →](<05_Data_protection_in_Model_Serving.md>) · section 4/5 of [Deploy models using Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about Model Serving and what it offers for ML and AI model deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Registered model in [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) or the [Workspace Model Registry](<../workspace_model_registry/_index.md>).
- Permissions on the registered models as described in [Serving endpoint ACLs](<../../26_Security_compliance/access_control/_index.md>).
  - MLflow 1.29 or higher.
- If you are using Azure Private Link to respect networking-related ingress rules configured on the workspace, Azure Private Link is only supported for model serving endpoints that use provisioned throughput or endpoints that serve custom models. See [Configure private connectivity to Azure resources](<../../26_Security_compliance/serverless_private_link/_index.md>).
- Workspace entitlements configured. See [Manage entitlements](<../../26_Security_compliance/entitlements.md>).

## Enable Model Serving for your workspace

No additional steps are required to enable Model Serving in your workspace.

## Limitations and region availability

Model Serving imposes default limits to ensure reliable performance. See [Model Serving limits and regions](<../model_serving_limits.md>). If you have feedback on these limits or an endpoint in an unsupported region, reach out to your Databricks account team.
