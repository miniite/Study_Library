---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/model_services/03_Grant_access_to_a_model_service"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom model services - Grant access to a model service

[← Create a custom model service](<02_Create_a_custom_model_service.md>) · [Configure features on a model service →](<04_Configure_features_on_a_model_serv.md>) · section 3/7 of [Custom model services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Create and manage custom model services in Unity Catalog to route inference requests, configure fallbacks, grant access, and monitor usage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, only the model service owner can query it. To let others query a model service, grant them `EXECUTE` on it, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema. If the model service logs to an inference table, grant `SELECT` on the table to let them read the logged requests and responses.

### UI

1. Open the model service in Catalog Explorer, or go to **AI Gateway** and select the service.
2. Go to the **Permissions** tab.
3. Click **Grant**.
4. Select the users, groups, or service principals to give access to.
5. Select the **EXECUTE** privilege.
6. Click **Grant**.

### REST API

```bash
databricks api patch \
  "/api/2.1/unity-catalog/permissions/model_service/main.default.my_model_service" \
  --json '{
    "changes": [
      { "principal": "data-team", "add": ["EXECUTE"] }
    ]
  }'
```

### CLI

Grant `EXECUTE` with the Databricks CLI. To install the CLI, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).

```bash
databricks grants update model_service main.default.my_model_service \
  --json '{"changes": [{"principal": "data-team", "add": ["EXECUTE"]}]}'
```

### Terraform

Grant `EXECUTE` with the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) and the `databricks_grant` resource:

```hcl
resource "databricks_grant" "example" {
  model_service = "main.default.my_model_service"
  principal     = "data-team"
  privileges    = ["EXECUTE"]
}
```

### DABs (Beta)

Add a `grants` block to the model service resource in your bundle and redeploy to grant access.

```yaml
resources:
  model_services:
    my_model_service:
      parent: schemas/main.default
      model_service_id: my_model_service
      comment: Routes chat traffic to a foundation model
      config:
        routing:
          destinations:
            - name: primary
              destination_type: DESTINATION_TYPE_PAY_PER_TOKEN_FOUNDATION_MODEL
              pay_per_token_config:
                model: models/system.ai.databricks-gpt-5
              traffic_percentage: 100
      grants:
        - principal: data-team
          privileges: [EXECUTE]
```

### Python SDK

Grant `EXECUTE` with the [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>):

```python
from databricks.sdk.service import catalog as c

w.grants.update(
    securable_type="model_service",
    full_name="main.default.my_model_service",
    changes=[c.PermissionsChange(principal="data-team", add=[c.Privilege.EXECUTE])],
)
```

### Go SDK

Grant `EXECUTE` with the [Databricks SDK for Go](<../../23_Developers/sdk_go/_index.md>):

```go
_, err := w.Grants.Update(ctx, catalog.UpdatePermissions{
	SecurableType: "model_service",
	FullName:      "main.default.my_model_service",
	Changes: []catalog.PermissionsChange{{
		Principal: "data-team",
		Add:       []catalog.Privilege{catalog.PrivilegeExecute},
	}},
})
```

### Java SDK

Grant `EXECUTE` with the [Databricks SDK for Java](<../../23_Developers/sdk_java/_index.md>):

```java
w.grants().update(
    new UpdatePermissions()
        .setSecurableType("model_service")
        .setFullName("main.default.my_model_service")
        .setChanges(Arrays.asList(
            new PermissionsChange().setPrincipal("data-team").setAdd(Arrays.asList(Privilege.EXECUTE)))));
```

See [Discover and govern access to model services](<../govern_model_services.md>) for more about granting and discovering access.
