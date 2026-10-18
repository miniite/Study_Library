---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/mcp_service_reference/04_Find_an_MCP"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP API and SDK reference - Find an MCP

[← Create an MCP](<03_Create_an_MCP.md>) · [Grant access →](<05_Grant_access.md>) · section 4/8 of [MCP API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Create HTTP connections and MCPs, discover available MCPs, manage provider sign-in, and update access with APIs and SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

List the MCPs you can access in a schema, then get an MCP's configuration by its resource name. For built-in MCPs, use `schemas/system.ai` as the parent.

### REST API

```bash
databricks api get \
  "/api/2.1/unity-catalog/mcp-services?parent=schemas/main.default&view=FULL"

databricks api get "/api/2.1/unity-catalog/mcp-services/main.default.my_mcp"
```

When the list response includes `next_page_token`, pass it as `page_token` in the next request. Continue until `next_page_token` is absent or empty.

### CLI

```bash
databricks ai-gateway list-mcp-services --parent schemas/main.default --view FULL

databricks ai-gateway get-mcp-service mcp-services/main.default.my_mcp
```

### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service import catalog as c

w = WorkspaceClient()

for service in w.ai_gateway.list_mcp_services(
    parent="schemas/main.default",
    view=c.ListMcpServicesRequestView.FULL,
):
    print(service.name)

service = w.ai_gateway.get_mcp_service(name="mcp-services/main.default.my_mcp")
```

List responses use `BASIC` view by default, which omits source-connection details and rate-limit principal names. Use `FULL` to include those fields. The CLI and Python iterator handle pagination for you.
