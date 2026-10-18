---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_function_serving/06_Update_an_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve feature tables - Update an endpoint

[← Query an endpoint](<05_Query_an_endpoint.md>) · [Update dependencies of a live Feature Serving endpoint →](<07_Update_dependencies_of_a_live_Feat.md>) · section 6/8 of [Serve feature tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Serve feature tables from Unity Catalog for real-time access using Feature Serving endpoints backed by a FeatureSpec, for models and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

To modify a Feature Serving endpoint's configuration (such as changing the `FeatureSpec` or workload size), always use the update APIs described in this section. Do not delete and recreate the endpoint to apply changes. Deleting a live endpoint causes immediate downtime and interrupts all applications that query it.

You can update an endpoint using the REST API, the Databricks SDK, or the Serving UI.

### Update an endpoint using APIs

#### Databricks SDK - Python

```python
from databricks.sdk import WorkspaceClient
workspace = WorkspaceClient()

workspace.serving_endpoints.update_config(
  name="my-serving-endpoint",
  served_entities=[
    ServedEntityInput(
      entity_name="main.default.customer_features",
      scale_to_zero_enabled=True,
      workload_size="Small"
    )
  ]
)
```

#### REST API

```bash
curl -X PUT -u token:$DATABRICKS_API_TOKEN ${WORKSPACE_URL}/api/2.0/serving-endpoints/<endpoint_name>/config \
  -H 'Content-Type: application/json' \
  -d '"served_entities": [
        {
            "name": "customer-features",
            "entity_name": "main.default.customer_features_new",
            "workload_size": "Small",
            "scale_to_zero_enabled": True
        }
    ]'
```

### Update an endpoint using the UI

Follow these steps to use the Serving UI:

1. In the left sidebar of the Azure Databricks workspace, click **Serving**.
2. In the table, click the name of the endpoint you want to update. The endpoint screen appears.
3. In the upper-right of the screen, click **Edit endpoint**.
4. In the **Edit serving endpoint** dialog, edit the endpoint settings as needed.
5. Click **Update** to save your changes.

![update an endpoint](<../../_media/update_endpoint_ab9776_b06ef8.png>)
