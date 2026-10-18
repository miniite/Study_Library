---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/inference_tables_serving_endpoints/03_Enable_and_disable_inference_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log requests and responses for serving endpoints (legacy) - Enable and disable inference tables

[← Requirements](<02_Requirements.md>) · [Query and analyze results in the inference table →](<04_Query_and_analyze_results_in_the_i.md>) · section 3/8 of [Log requests and responses for serving endpoints (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Log requests and responses from model serving endpoints to inference tables to monitor model quality, debug production issues, and build training data (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section shows you how to enable or disable inference tables using the Serving UI. The owner of the inference tables is the user who enabled the inference table. All access control lists (ACLs) on the table follow the standard Unity Catalog permissions and can be modified by the table owner.

To enable inference tables during endpoint creation use the following steps:

1. Click **Serving** in the Azure Databricks UI.
2. Click **Create serving endpoint**.
3. In the AI Gateway section, select **Enable inference tables**.

You can also enable inference tables on an existing endpoint. To edit an existing endpoint configuration do the following:

1. In the AI Gateway section, click **Edit AI Gateway**.
2. Select **Enable inference tables**.

Follow these instructions to disable inference tables:

1. Navigate to your endpoint page.
2. Click **Edit AI Gateway**.
3. Click **Enable inference table** to remove the checkmark.
4. After you are satisfied with the AI Gateway (legacy) specifications, click **Update**.

### Enable inference tables for agents

You can also enable inference tables for deployed agents, these inference tables store payload and request details as well as MLflow Trace logs.

Enable inference tables for agents using the following methods:

- Agents deployed using the `mlflow.deploy()` API have inference tables automatically enabled. See [Deploy an agent for AI applications (Model Serving)](<../../13_Develop_agents/deploy_agent/_index.md>).
- For programmatic deployments, set the `ENABLE_MLFLOW_TRACING` environment variable to `True` in the endpoint configuration. See [Add plain text environment variables](<../../15_Machine_learning/store_env_variable_model_serving/_index.md>).

To learn more about MLflow agent tracing, see [Tracing overview](<../../13_Develop_agents/overview.md>).
