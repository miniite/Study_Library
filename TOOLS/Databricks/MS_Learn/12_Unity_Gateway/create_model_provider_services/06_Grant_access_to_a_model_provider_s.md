---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_model_provider_services/06_Grant_access_to_a_model_provider_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage providers with Model Provider Services - Grant access to a model provider service

[← Back a provider credential with a Unity Catalog secret](<05_Back_a_provider_credential_with_a.md>) · [Configure features →](<07_Configure_features.md>) · section 6/10 of [Create and manage providers with Model Provider Services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Create and manage a model provider service in Unity Catalog. Register an external provider, store credentials, grant access, and configure AI Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, only the model provider service owner can query it. To let others query a model provider service, grant them `EXECUTE` on it, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema. If the model provider service logs to an inference table, grant `SELECT` on the table to let them read the logged requests and responses.

### UI

1. Open the model provider service in Catalog Explorer, or go to **AI Gateway** and select the service.
2. Go to the **Permissions** tab.
3. Click **Grant**.
4. Select the users, groups, or service principals to give access to.
5. Select the **EXECUTE** privilege.
6. Click **Grant**.

### REST API

```bash
databricks api patch \
  "/api/2.1/unity-catalog/permissions/model_provider_service/main.default.my_provider" \
  --json '{
    "changes": [
      { "principal": "data-team", "add": ["EXECUTE"] }
    ]
  }'
```

### CLI

Grant `EXECUTE` with the Databricks CLI. To install the CLI, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).

```bash
databricks grants update model_provider_service main.default.my_provider \
  --json '{"changes": [{"principal": "data-team", "add": ["EXECUTE"]}]}'
```

### Terraform

Grant `EXECUTE` with the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) and the `databricks_grant` resource:

```hcl
resource "databricks_grant" "example" {
  model_provider_service = "main.default.my_provider"
  principal              = "data-team"
  privileges             = ["EXECUTE"]
}
```

### DABs (Beta)

Add a `grants` block to the model provider service resource in your bundle and redeploy to grant access.

```yaml
variables:
  provider_api_key:
    description: Provider API key.

resources:
  model_provider_services:
    my_provider:
      parent: schemas/main.default
      model_provider_service_id: my_provider
      comment: Routes to a custom OpenAI-compatible provider
      config:
        provider_type: EXTERNAL_MODEL_PROVIDER_TYPE_CUSTOM
        targets:
          - model: gpt-4o
            native_api_types: [openai/v1/chat/completions]
        custom:
          direct:
            base_url: https://api.example.com/v1
            api_key:
              plaintext: ${var.provider_api_key}
      grants:
        - principal: data-team
          privileges: [EXECUTE]
```

### Python SDK

Grant `EXECUTE` with the [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>):

```python
from databricks.sdk.service import catalog as c

w.grants.update(
    securable_type="model_provider_service",
    full_name="main.default.my_provider",
    changes=[c.PermissionsChange(principal="data-team", add=[c.Privilege.EXECUTE])],
)
```

### Go SDK

Grant `EXECUTE` with the [Databricks SDK for Go](<../../23_Developers/sdk_go/_index.md>):

```go
_, err := w.Grants.Update(ctx, catalog.UpdatePermissions{
	SecurableType: "model_provider_service",
	FullName:      "main.default.my_provider",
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
        .setSecurableType("model_provider_service")
        .setFullName("main.default.my_provider")
        .setChanges(Arrays.asList(
            new PermissionsChange().setPrincipal("data-team").setAdd(Arrays.asList(Privilege.EXECUTE)))));
```

For more about granting and discovering access, see [Discover and govern access to external model providers (model provider services)](<../govern_model_provider_services.md>).
