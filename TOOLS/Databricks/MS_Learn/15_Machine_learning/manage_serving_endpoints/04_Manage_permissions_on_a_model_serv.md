---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/manage_serving_endpoints/04_Manage_permissions_on_a_model_serv"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage model serving endpoints - Manage permissions on a model serving endpoint

[← Debug a model serving endpoint](<03_Debug_a_model_serving_endpoint.md>) · [Add a serverless usage policy for a model serving endpoint →](<05_Add_a_serverless_usage_policy_for.md>) · section 4/6 of [Manage model serving endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to manage model serving endpoints with Model Serving for model deployment and model inference.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/manage-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must have at least the CAN MANAGE permission on a serving endpoint to modify permissions. For more information on the permission levels, see [Serving endpoint ACLs](<../../26_Security_compliance/access_control/_index.md>).

Note

When you update an endpoint, Databricks re-validates the recorded creator's workspace membership and served entity grants. For details, see [Identity and access](<../create_manage_serving_endpoints/_index.md>).

Get the list of permissions on the serving endpoint.

### UI

Click the Permissions button at the top right of the UI.

![Manage permissions of a model serving endpoint using the Serving UI.](<../../_media/edit_permissions_aff01f_dbc3e4.png>)

### Databricks CLI

```bash
databricks permissions get serving-endpoints <endpoint-id>
```

Grant user `jsmith@example.com` the CAN QUERY permission on the serving endpoint.

```bash
databricks permissions update serving-endpoints <endpoint-id> --json '{
  "access_control_list": [
    {
      "user_name": "jsmith@example.com",
      "permission_level": "CAN_QUERY"
    }
  ]
}'
```

You can also modify serving endpoint permissions using the [Permissions API](https://docs.databricks.com/api/workspace/permissions).
