---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_model_provider_services/10_Delete_a_model_provider_service"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage providers with Model Provider Services - Delete a model provider service

[← Update a model provider service](<09_Update_a_model_provider_service.md>) · [overview ↑](<_index.md>) · section 10/10 of [Create and manage providers with Model Provider Services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Create and manage a model provider service in Unity Catalog. Register an external provider, store credentials, grant access, and configure AI Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must be an owner or have `MANAGE`.

### UI

Open the model provider service in the Unity Gateway UI or Catalog Explorer and select **Delete** from the kebab menu.

### REST API

```bash
databricks api delete "/api/2.1/unity-catalog/model-provider-services/main.default.my_provider"
```

### CLI

```bash
databricks ai-gateway delete-model-provider-service model-provider-services/main.default.my_provider
```

### Terraform

Run `terraform destroy`, or remove the resource block and re-apply.

### DABs (Beta)

Remove the resource from the bundle and run `databricks bundle deploy` to delete it. `databricks bundle destroy` also works, but it removes every resource the bundle manages, not just this one.

### Python SDK

```python
w.ai_gateway.delete_model_provider_service(
    name="model-provider-services/main.default.my_provider"
)
```

### Go SDK

```go
err := w.AiGateway.DeleteModelProviderService(ctx,
	catalog.DeleteModelProviderServiceRequest{
		Name: "model-provider-services/main.default.my_provider",
	})
```

### Go Modular SDK

```go
err := c.DeleteModelProviderService(ctx,
	aigateway.DeleteModelProviderServiceRequest{
		Name: ptr("model-provider-services/main.default.my_provider"),
	})
```

### Java SDK

```java
w.aiGateway()
    .deleteModelProviderService(
        new DeleteModelProviderServiceRequest()
            .setName("model-provider-services/main.default.my_provider"));
```

### JS Modular SDK

```typescript
await client.deleteModelProviderService({
  name: 'model-provider-services/main.default.my_provider',
});
```

## Next steps

- [Query external model providers (model provider services)](<../query_model_provider_services.md>)
- [Discover and govern access to external model providers (model provider services)](<../govern_model_provider_services.md>)
- [Model providers external to Databricks](<../model_provider_services.md>)
