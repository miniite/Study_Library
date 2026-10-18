---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_function_serving/08_Delete_an_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve feature tables - Delete an endpoint

[← Update dependencies of a live Feature Serving endpoint](<07_Update_dependencies_of_a_live_Feat.md>) · [overview ↑](<_index.md>) · section 8/8 of [Serve feature tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Serve feature tables from Unity Catalog for real-time access using Feature Serving endpoints backed by a FeatureSpec, for models and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/feature-function-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

This action is irreversible. Deleting a Feature Serving endpoint causes immediate downtime for any applications querying it. If you want to change the endpoint's configuration, use [Update an endpoint](#update-an-endpoint) instead of deleting and recreating the endpoint.

You can delete an endpoint using the REST API, the Databricks SDK, the Python API, or the Serving UI.

### Delete an endpoint using APIs

#### Databricks SDK - Python

```python
from databricks.sdk import WorkspaceClient
workspace = WorkspaceClient()

workspace.serving_endpoints.delete(name="customer-features")
```

#### Python API

```python
fe.delete_feature_serving_endpoint(name="customer-features")
```

#### REST API

```bash
curl -X DELETE -u token:$DATABRICKS_API_TOKEN ${WORKSPACE_URL}/api/2.0/serving-endpoints/<endpoint_name>
```

### Delete an endpoint using the UI

Follow these steps to delete an endpoint using the Serving UI:

1. In the left sidebar of the Azure Databricks workspace, click **Serving**.
2. In the table, click the name of the endpoint you want to delete. The endpoint screen appears.
3. In the upper-right of the screen, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) and select **Delete**.

![delete an endpoint](<../../_media/delete_endpoint_5380d8_e879fe.png>)

## Monitor the health of an endpoint

For information about the logs and metrics available for Feature Serving endpoints, see [Monitor model quality and endpoint health](<../monitor_diagnose_endpoints.md>).

## Access control

For information about permissions on Feature Serving endpoints, see [Manage permissions on a model serving endpoint](<../manage_serving_endpoints/_index.md>).

## Example notebook

This notebook illustrates how to use the Databricks SDK to create a Feature Serving endpoint using Databricks Online Feature Store.

#### Feature Serving example notebook with online store

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/feature-function-serving-online-store-dbsdk.html)
