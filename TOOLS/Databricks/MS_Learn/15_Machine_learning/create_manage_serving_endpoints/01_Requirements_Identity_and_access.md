---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/create_manage_serving_endpoints/01_Requirements_Identity_and_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-manage-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create custom model serving endpoints - Requirements + Identity and access

[← overview](<_index.md>) · [Create an endpoint →](<02_Create_an_endpoint.md>) · section 1/4 of [Create custom model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to create and configure model serving endpoints that serve custom models or custom code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-manage-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-manage-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Your workspace must be in a [supported region](<../model_serving_limits.md#regions>).
- If you use custom libraries or libraries from a private mirror server with your model, see [Use custom Python libraries with Model Serving](<../private_libraries_model_serving.md>) before you create the model endpoint.
- For creating endpoints using the MLflow Deployments SDK, you must install the MLflow Deployment client. To install it, run:

```python
import mlflow.deployments

client = mlflow.deployments.get_deploy_client("databricks")
```

To create or update a model serving endpoint, both the caller and the endpoint's recorded creator must:

- Be a member of the workspace.
- Hold the `workspace-access` entitlement.

### Creator identity

When you create an endpoint, Databricks records the calling identity as the endpoint's **creator**. This identity — typically a service principal — is used to access Unity Catalog resources on behalf of the endpoint and cannot be changed after creation.

If the recorded creator lacks the required Unity Catalog grants or has been removed from the workspace, you must delete the endpoint and recreate it under a service principal that has the required permissions and is a current workspace member.

Configuration and served-entity updates re-evaluate the recorded creator's workspace membership and grants. Updates fail with `PERMISSION_DENIED` if the recorded creator is no longer a workspace member, even when the caller has valid permissions.

### Served entity grants

The recorded creator must hold the following grants on each served entity. Grants validated at endpoint creation or update cause the request to fail with `PERMISSION_DENIED` if missing. Grants required at query time are not validated upfront — missing grants cause runtime errors when the endpoint serves traffic.

| Resource type | Required grant | When validated |
| --- | --- | --- |
| Unity Catalog model | `USE CATALOG` on the catalog, `USE SCHEMA` on the schema, `EXECUTE` on the model | Endpoint creation or update |

Note

If a Unity Catalog model declares transitive function dependencies, the recorded creator also needs `EXECUTE` on those upstream functions.

### Manage endpoint access

To understand access control options for model serving endpoints, see [Manage permissions on a model serving endpoint](<../manage_serving_endpoints/_index.md>).
