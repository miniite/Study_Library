---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/mcp_service_reference/03_Create_an_MCP"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP API and SDK reference - Create an MCP

[← Create a connection](<02_Create_a_connection.md>) · [Find an MCP →](<04_Find_an_MCP.md>) · section 3/8 of [MCP API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Create HTTP connections and MCPs, discover available MCPs, manage provider sign-in, and update access with APIs and SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The MCP references an existing HTTP connection. To limit the tools it exposes, configure [tool selection](<../govern_mcp_service/_index.md>).

### REST API

Send a `POST` to [/api/2.1/unity-catalog/mcp-services](https://docs.databricks.com/api/ai-gateway/v1/create-mcp-service), passing `parent` and `mcp_service_id` as query parameters. `config.source_connection.name` identifies the Unity Catalog HTTP connection to the MCP server. Set `include_tool_selectors` to restrict tools, or omit it to expose all tools. See [Choose available tools](<../govern_mcp_service/_index.md>).

```bash
databricks api post \
  "/api/2.1/unity-catalog/mcp-services?parent=schemas/main.default&mcp_service_id=my_mcp" \
  --json '{
  "comment": "External MCP server",
  "config": {
    "source_connection": {
      "name": "connections/main.default.my_connection"
    }
  }
}'
```

### CLI

Pass the parent schema and MCP name, and supply the configuration with `--json`. Set `include_tool_selectors` to restrict tools, or omit it to expose all tools.

```bash
databricks ai-gateway create-mcp-service schemas/main.default my_mcp --json '{
  "comment": "External MCP server",
  "config": {
    "source_connection": {
      "name": "connections/main.default.my_connection"
    }
  }
}'
```

### Terraform

Create and manage an MCP with the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) and the [databricks\_ai\_gateway\_mcp\_service](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/ai_gateway_mcp_service) resource:

```hcl
resource "databricks_ai_gateway_mcp_service" "example" {
  parent         = "schemas/main.default"
  mcp_service_id = "my_mcp"
  comment        = "External MCP server"

  config = {
    source_connection = {
      name = "connections/main.default.my_connection"
    }
  }
}
```

### Bundles (Beta)

Define the MCP in a [bundle](<../../23_Developers/bundles_ac2b9f.md>) and deploy it with `databricks bundle deploy`. [MCP resources](<../../23_Developers/resources/_index.md>) require Databricks CLI version 1.17.0 and above and the [direct deployment engine](<../../23_Developers/direct.md>).

```yaml
resources:
  mcp_services:
    my_mcp:
      parent: schemas/main.default
      mcp_service_id: my_mcp
      comment: External MCP server
      config:
        source_connection:
          name: connections/main.default.my_connection
```

### Python SDK

Create and manage an MCP with the [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>):

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service import catalog as c

w = WorkspaceClient()

mcp_service = w.ai_gateway.create_mcp_service(
    parent="schemas/main.default",
    mcp_service_id="my_mcp",
    mcp_service=c.McpService(
        comment="External MCP server",
        config=c.McpServiceConfig(
            source_connection=c.McpServiceConfigSourceConnection(
                name="connections/main.default.my_connection"
            ),
        ),
    ),
)
```

### Go SDK

Create and manage an MCP with the [Databricks SDK for Go](<../../23_Developers/sdk_go/_index.md>):

```go
mcpService, err := w.AiGateway.CreateMcpService(ctx, catalog.CreateMcpServiceRequest{
	Parent:       "schemas/main.default",
	McpServiceId: "my_mcp",
	McpService: catalog.McpService{
		Comment: "External MCP server",
		Config: &catalog.McpServiceConfig{
			SourceConnection: &catalog.McpServiceConfigSourceConnection{
				Name: "connections/main.default.my_connection",
			},
		},
	},
})
```

### Go Modular SDK

Create and manage an MCP Service with the [Databricks AI Gateway SDK for Go](https://pkg.go.dev/github.com/databricks/sdk-go/aigateway). Optional fields are pointers, so the example uses a one-line helper, `func ptr[T any](v T) *T { return &v }`.

```go
mcpService, err := c.CreateMcpService(ctx, aigateway.CreateMcpServiceRequest{
	Parent:       ptr("schemas/main.default"),
	McpServiceId: ptr("my_mcp"),
	McpService: &aigateway.McpService{
		Comment: ptr("External MCP server"),
		Config: &aigateway.McpServiceConfig{
			Source: &aigateway.McpServiceConfig_Source_SourceConnection{
				SourceConnection: aigateway.McpServiceConfig_SourceConnection{
					Name: ptr("connections/main.default.my_connection"),
				},
			},
		},
	},
})
```

### Java SDK

Create and manage an MCP with the [Databricks SDK for Java](<../../23_Developers/sdk_java/_index.md>):

```java
McpService mcpService =
    w.aiGateway()
        .createMcpService(
            new CreateMcpServiceRequest()
                .setParent("schemas/main.default")
                .setMcpServiceId("my_mcp")
                .setMcpService(
                    new McpService()
                        .setComment("External MCP server")
                        .setConfig(
                            new McpServiceConfig()
                                .setSourceConnection(
                                    new McpServiceConfigSourceConnection()
                                        .setName("connections/main.default.my_connection")))));
```

### JS Modular SDK

Create and manage an MCP with the [JavaScript SDK](https://www.npmjs.com/package/@databricks/sdk-aigateway):

```typescript
const created = await client.createMcpService({
  parent: 'schemas/main.default',
  mcpServiceId: 'my_mcp',
  mcpService: {
    comment: 'External MCP server',
    config: {
      source: {
        $case: 'sourceConnection',
        sourceConnection: { name: 'connections/main.default.my_connection' },
      },
    },
  },
});
```
