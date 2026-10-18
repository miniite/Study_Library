---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/model_services/05_Update_a_model_service"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom model services - Update a model service

[← Configure features on a model service](<04_Configure_features_on_a_model_serv.md>) · [Delete a model service →](<06_Delete_a_model_service.md>) · section 5/7 of [Custom model services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Create and manage custom model services in Unity Catalog to route inference requests, configure fallbacks, grant access, and monitor usage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must be an owner or have `MANAGE`.

### UI

Edit the model service's configuration from the Unity Gateway UI or Catalog Explorer. Changes apply in place.

### REST API

```bash
databricks api patch \
  "/api/2.1/unity-catalog/model-services/main.default.my_model_service?update_mask=comment" \
  --json '{"comment": "Updated: routes chat traffic"}'
```

### CLI

```bash
databricks ai-gateway update-model-service model-services/main.default.my_model_service comment \
  --json '{"comment": "Updated: routes chat traffic"}'
```

### Terraform

Edit `comment` (or any other mutable field) on the `databricks_ai_gateway_model_service` resource and re-apply. Changes apply in place.

### DABs (Beta)

Edit `comment` (or any other mutable field) in the bundle resource and run `databricks bundle deploy`. Changes apply in place.

### Python SDK

```python
from databricks.sdk.service import catalog as c
from google.protobuf.field_mask_pb2 import FieldMask

updated = w.ai_gateway.update_model_service(
    name="model-services/main.default.my_model_service",
    update_mask=FieldMask(paths=["comment"]),
    model_service=c.ModelService(comment="Updated: routes chat traffic"),
)
```

### Go SDK

```go
updated, err := w.AiGateway.UpdateModelService(ctx, catalog.UpdateModelServiceRequest{
	Name:         "model-services/main.default.my_model_service",
	UpdateMask:   *fieldmask.New([]string{"comment"}),
	ModelService: catalog.ModelService{Comment: "Updated: routes chat traffic"},
})
```

### Go Modular SDK

```go
mask, err := types.NewFieldMask[aigateway.ModelService]("comment")
updated, err := c.UpdateModelService(ctx, aigateway.UpdateModelServiceRequest{
	ModelService: &aigateway.ModelService{
		Name:    ptr("model-services/main.default.my_model_service"),
		Comment: ptr("Updated: routes chat traffic"),
	},
	UpdateMask: mask,
})
```

### Java SDK

```java
ModelService updated =
    w.aiGateway()
        .updateModelService(
            new UpdateModelServiceRequest()
                .setName("model-services/main.default.my_model_service")
                .setUpdateMask(FieldMask.newBuilder().addPaths("comment").build())
                .setModelService(
                    new ModelService().setComment("Updated: routes chat traffic")));
```

### JS Modular SDK

```typescript
import { modelServiceFieldMask } from '@databricks/sdk-aigateway/v1';

const updated = await client.updateModelService({
  modelService: {
    name: 'model-services/main.default.my_model_service',
    comment: 'Updated: routes chat traffic',
  },
  updateMask: modelServiceFieldMask('comment'),
});
```
