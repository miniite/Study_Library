---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_model_provider_services/09_Update_a_model_provider_service"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage providers with Model Provider Services - Update a model provider service

[← Configure endpoint routes for a custom provider](<08_Configure_endpoint_routes_for_a_cu.md>) · [Delete a model provider service →](<10_Delete_a_model_provider_service.md>) · section 9/10 of [Create and manage providers with Model Provider Services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Create and manage a model provider service in Unity Catalog. Register an external provider, store credentials, grant access, and configure AI Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must be an owner or have `MANAGE`. The provider type is immutable.

### UI

Edit the model provider service's configuration from the Unity Gateway UI or Catalog Explorer. Changes apply in place.

### REST API

```bash
databricks api patch \
  "/api/2.1/unity-catalog/model-provider-services/main.default.my_provider?update_mask=comment" \
  --json '{"comment": "Updated: routes to a custom provider"}'
```

### CLI

```bash
databricks ai-gateway update-model-provider-service model-provider-services/main.default.my_provider comment \
  --json '{"comment": "Updated: routes to a custom provider"}'
```

### Terraform

Edit `comment` (or any other mutable field) on the `databricks_ai_gateway_model_provider_service` resource and re-apply. Changes apply in place.

### DABs (Beta)

Edit `comment` (or any other mutable field) in the bundle resource and run `databricks bundle deploy`. Changes apply in place.

### Python SDK

```python
from databricks.sdk.service import catalog as c
from google.protobuf.field_mask_pb2 import FieldMask

updated = w.ai_gateway.update_model_provider_service(
    name="model-provider-services/main.default.my_provider",
    update_mask=FieldMask(paths=["comment"]),
    model_provider_service=c.ModelProviderService(
        comment="Updated: routes to a custom provider"
    ),
)
```

### Go SDK

```go
updated, err := w.AiGateway.UpdateModelProviderService(ctx,
	catalog.UpdateModelProviderServiceRequest{
		Name:       "model-provider-services/main.default.my_provider",
		UpdateMask: *fieldmask.New([]string{"comment"}),
		ModelProviderService: catalog.ModelProviderService{
			Comment: "Updated: routes to a custom provider",
		},
	})
```

### Go Modular SDK

```go
mask, err := types.NewFieldMask[aigateway.ModelProviderService]("comment")
updated, err := c.UpdateModelProviderService(ctx,
	aigateway.UpdateModelProviderServiceRequest{
		ModelProviderService: &aigateway.ModelProviderService{
			Name:    ptr("model-provider-services/main.default.my_provider"),
			Comment: ptr("Updated: routes to a custom provider"),
		},
		UpdateMask: mask,
	})
```

### Java SDK

```java
ModelProviderService updated =
    w.aiGateway()
        .updateModelProviderService(
            new UpdateModelProviderServiceRequest()
                .setName("model-provider-services/main.default.my_provider")
                .setUpdateMask(FieldMask.newBuilder().addPaths("comment").build())
                .setModelProviderService(
                    new ModelProviderService()
                        .setComment("Updated: routes to a custom provider")));
```

### JS Modular SDK

```typescript
import { modelProviderServiceFieldMask } from '@databricks/sdk-aigateway/v1';

const updated = await client.updateModelProviderService({
  modelProviderService: {
    name: 'model-provider-services/main.default.my_provider',
    comment: 'Updated: routes to a custom provider',
  },
  updateMask: modelProviderServiceFieldMask('comment'),
});
```
