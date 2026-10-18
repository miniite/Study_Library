---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/inference_tables_serving_endpoints/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log requests and responses for serving endpoints (legacy) - Requirements

[← What are inference tables enabled by AI Gateway (legacy)?](<01_What_are_inference_tables_enabled.md>) · [Enable and disable inference tables →](<03_Enable_and_disable_inference_table.md>) · section 2/8 of [Log requests and responses for serving endpoints (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Log requests and responses from model serving endpoints to inference tables to monitor model quality, debug production issues, and build training data (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- inference tables enabled by AI Gateway (legacy) are supported for endpoints that serve any of the following:
  - [Provisioned throughput](<../foundation_model_apis.md#throughput>) workload
  - [Pay-per-token](<../foundation_model_apis.md#token-foundation-apis>) model
  - [External models](<../external_models/_index.md>)
  - [Deployed agent](<../../13_Develop_agents/deploy_agent/_index.md>)
  - [Custom models](<../../15_Machine_learning/custom_models/_index.md>)
- A Databricks workspace in a region where model serving is supported. See [Model serving features availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).
- [Serverless compute](<../../18_Compute/serverless.md>) has to be enabled in the workspace.
- For workspaces that have private connectivity configured on the Unity Catalog storage account, follow the steps in [Configure private connectivity to Azure resources](<../../26_Security_compliance/serverless_private_link/_index.md>).
- Databricks recommends that you [enable predictive optimization](<../../21_Tables/predictive_optimization/02_Enable_predictive_optimization.md#enable-predictive-optimization>) for optimized performance of your inference tables.

- Your workspace must have Unity Catalog enabled.
- Both the creator of the endpoint and the modifier must have **Can Manage** permission on the endpoint. See [Access control lists](<../../26_Security_compliance/access_control/_index.md>).
- Both the creator of the endpoint and the modifier must have the following [permissions](<../../27_Unity_Catalog/manage_privileges/_index.md>) in Unity Catalog:
  - `USE CATALOG` permissions on the specified catalog.
  - `USE SCHEMA` permissions on the specified schema.
  - `CREATE TABLE` permissions in the schema.
- The catalog cannot be an OpenSharing catalog to the current metastore.

Note

Specifying an existing table is not supported. Azure Databricks automatically creates a new inference table when you create an endpoint or update the AI Gateway (legacy) configuration with inference table config enabled.

Warning

The inference table could stop logging data or become corrupted if you do any of the following:

- Change the table schema.
- Change the table name.
- Delete the table.
