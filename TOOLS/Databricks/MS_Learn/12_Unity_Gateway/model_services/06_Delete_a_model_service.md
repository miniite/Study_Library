---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/model_services/06_Delete_a_model_service"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom model services - Delete a model service

[← Update a model service](<05_Update_a_model_service.md>) · [Governance and privileges →](<07_Governance_and_privileges.md>) · section 6/7 of [Custom model services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Create and manage custom model services in Unity Catalog to route inference requests, configure fallbacks, grant access, and monitor usage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must be an owner or have `MANAGE`. System-provided model services in `system.ai` cannot be deleted.

### UI

Open the model service in the Unity Gateway UI or Catalog Explorer and select **Delete** from the kebab menu.

### REST API

```bash
databricks api delete "/api/2.1/unity-catalog/model-services/main.default.my_model_service"
```

### CLI

```bash
databricks ai-gateway delete-model-service model-services/main.default.my_model_service
```

### Terraform

Run `terraform destroy`, or remove the resource block and re-apply.

### DABs (Beta)

Remove the resource from the bundle and run `databricks bundle deploy` to delete it. `databricks bundle destroy` also works, but it removes every resource the bundle manages, not just this one.

### Python SDK

```python
w.ai_gateway.delete_model_service(name="model-services/main.default.my_model_service")
```

### Go SDK

```go
err := w.AiGateway.DeleteModelService(ctx, catalog.DeleteModelServiceRequest{
	Name: "model-services/main.default.my_model_service",
})
```

### Go Modular SDK

```go
err := c.DeleteModelService(ctx, aigateway.DeleteModelServiceRequest{
	Name: ptr("model-services/main.default.my_model_service"),
})
```

### Java SDK

```java
w.aiGateway()
    .deleteModelService(
        new DeleteModelServiceRequest().setName("model-services/main.default.my_model_service"));
```

### JS Modular SDK

```typescript
await client.deleteModelService({ name: 'model-services/main.default.my_model_service' });
```
