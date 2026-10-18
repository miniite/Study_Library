---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/mcp_service_reference/08_Delete_an_MCP"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP API and SDK reference - Delete an MCP

[← Update an MCP](<07_Update_an_MCP.md>) · [overview ↑](<_index.md>) · section 8/8 of [MCP API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Create HTTP connections and MCPs, discover available MCPs, manage provider sign-in, and update access with APIs and SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Delete only the MCP you intend to remove. Clients configured with its URL can no longer call it.

You can also pass the MCP's current `etag` to make deletion conditional on it not having changed since the last read. URL-encode the `etag` in REST query strings.

### REST API

```bash
databricks api delete "/api/2.1/unity-catalog/mcp-services/main.default.my_mcp"
```

### CLI

```bash
databricks ai-gateway delete-mcp-service mcp-services/main.default.my_mcp
```

### Terraform

Remove the MCP resource from your configuration and run `terraform apply`. Review the plan before applying it.

### Bundles (Beta)

Remove the MCP resource from the bundle and run `databricks bundle deploy`. Review the deployment changes before applying them.

### Python SDK

```python
w.ai_gateway.delete_mcp_service(name="mcp-services/main.default.my_mcp")
```

### Go SDK

```go
err := w.AiGateway.DeleteMcpService(ctx, catalog.DeleteMcpServiceRequest{
	Name: "mcp-services/main.default.my_mcp",
})
```

### Go Modular SDK

```go
err := c.DeleteMcpService(ctx, aigateway.DeleteMcpServiceRequest{
	Name: ptr("mcp-services/main.default.my_mcp"),
})
```

### Java SDK

```java
w.aiGateway().deleteMcpService(new DeleteMcpServiceRequest().setName("mcp-services/main.default.my_mcp"));
```

### JS Modular SDK

```typescript
await client.deleteMcpService({ name: 'mcp-services/main.default.my_mcp' });
```

## Additional resources

- [MCP REST API](https://docs.databricks.com/api/ai-gateway/v1/mcp-service)
- [HTTP connection setup and authentication](<../../06_Data_guides/http/_index.md>)
- [Use MCP tools in a Python agent](<../../13_Develop_agents/use_mcp_tools/_index.md>)
