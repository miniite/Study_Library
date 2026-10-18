---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/mcp_service_reference/07_Update_an_MCP"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP API and SDK reference - Update an MCP

[← Manage provider sign-in](<06_Manage_provider_sign_in.md>) · [Delete an MCP →](<08_Delete_an_MCP.md>) · section 7/8 of [MCP API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Create HTTP connections and MCPs, discover available MCPs, manage provider sign-in, and update access with APIs and SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These examples update the MCP comment. The MCP name cannot be changed.

Set `update_mask` to the fields you want to change, such as `comment`, `config.source_connection.name`, `config.include_tool_selectors`, or `config.rate_limits`. Using `config` replaces the whole configuration and clears omitted optional fields. When changing the connection, the MCP owner also needs `USE CONNECTION` on the new connection.

For a conditional update, first [get the MCP](#find-a-service) and pass its `etag` with the update. The update succeeds only if the MCP hasn't changed since that read. URL-encode the `etag` when adding it to a REST query string.

### REST API

```bash
databricks api patch \
  "/api/2.1/unity-catalog/mcp-services/main.default.my_mcp?update_mask=comment" \
  --json '{"comment": "Updated: governs an MCP server"}'
```

### CLI

```bash
databricks ai-gateway update-mcp-service mcp-services/main.default.my_mcp comment \
  --json '{"comment": "Updated: governs an MCP server"}'
```

### Terraform

Edit `comment` (or any other mutable field) on the `databricks_ai_gateway_mcp_service` resource and re-apply. Changes apply in place.

### Bundles (Beta)

Edit `comment` (or any other mutable field) in the bundle resource and run `databricks bundle deploy`. Changes apply in place.

### Python SDK

```python
from databricks.sdk.service import catalog as c
from databricks.sdk.common.types.fieldmask import FieldMask

updated = w.ai_gateway.update_mcp_service(
    name="mcp-services/main.default.my_mcp",
    update_mask=FieldMask(["comment"]),
    mcp_service=c.McpService(comment="Updated: governs an MCP server"),
)
```

### Go SDK

```go
updated, err := w.AiGateway.UpdateMcpService(ctx, catalog.UpdateMcpServiceRequest{
	Name:       "mcp-services/main.default.my_mcp",
	UpdateMask: *fieldmask.New([]string{"comment"}),
	McpService: catalog.McpService{Comment: "Updated: governs an MCP server"},
})
```

### Go Modular SDK

```go
mask, err := types.NewFieldMask[aigateway.McpService]("comment")
updated, err := c.UpdateMcpService(ctx, aigateway.UpdateMcpServiceRequest{
	McpService: &aigateway.McpService{
		Name:    ptr("mcp-services/main.default.my_mcp"),
		Comment: ptr("Updated: governs an MCP server"),
	},
	UpdateMask: mask,
})
```

### Java SDK

```java
McpService updated =
    w.aiGateway()
        .updateMcpService(
            new UpdateMcpServiceRequest()
                .setName("mcp-services/main.default.my_mcp")
                .setUpdateMask(FieldMask.newBuilder().addPaths("comment").build())
                .setMcpService(new McpService().setComment("Updated: governs an MCP server")));
```

### JS Modular SDK

```typescript
import { mcpServiceFieldMask } from '@databricks/sdk-aigateway/v1';

const updated = await client.updateMcpService({
  mcpService: {
    name: 'mcp-services/main.default.my_mcp',
    comment: 'Updated: governs an MCP server',
  },
  updateMask: mcpServiceFieldMask('comment'),
});
```

### Example: update tool selection

To expose only tools whose names start with `get_`:

```bash
databricks api patch \
  "/api/2.1/unity-catalog/mcp-services/main.default.my_mcp?update_mask=config.include_tool_selectors" \
  --json '{
    "config": {
      "include_tool_selectors": ["get_*"]
    }
  }'
```

An empty `include_tool_selectors` list exposes all tools. See [Choose available tools](<../govern_mcp_service/_index.md>) for the UI steps.
