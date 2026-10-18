---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/mcp_service_reference/05_Grant_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP API and SDK reference - Grant access

[← Find an MCP](<04_Find_an_MCP.md>) · [Manage provider sign-in →](<06_Manage_provider_sign_in.md>) · section 5/8 of [MCP API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Create HTTP connections and MCPs, discover available MCPs, manage provider sign-in, and update access with APIs and SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/mcp-service-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These examples grant `EXECUTE` on the MCP. For the full access requirements, including parent permissions, see [Share an MCP](<../govern_mcp_service/_index.md>).

### REST API

```bash
databricks api patch \
  "/api/2.1/unity-catalog/permissions/mcp_service/main.default.my_mcp" \
  --json '{
    "changes": [
      { "principal": "data-team", "add": ["EXECUTE"] }
    ]
  }'
```

### CLI

Grant `EXECUTE` with the Databricks CLI:

```bash
databricks grants update mcp_service main.default.my_mcp \
  --json '{"changes": [{"principal": "data-team", "add": ["EXECUTE"]}]}'
```

### Terraform

Grant `EXECUTE` with the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) and the `databricks_grant` resource:

```hcl
resource "databricks_grant" "example" {
  mcp_service = "main.default.my_mcp"
  principal   = "data-team"
  privileges  = ["EXECUTE"]
}
```

### Bundles (Beta)

Add a `grants` block to the MCP resource in your bundle and redeploy to grant access.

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
      grants:
        - principal: data-team
          privileges: [EXECUTE]
```

### Python SDK

Grant `EXECUTE` with the [Databricks SDK for Python](<../../23_Developers/sdk_python/_index.md>):

```python
from databricks.sdk.service import catalog as c

w.grants.update(
    securable_type="mcp_service",
    full_name="main.default.my_mcp",
    changes=[c.PermissionsChange(principal="data-team", add=[c.Privilege.EXECUTE])],
)
```

### Go SDK

Grant `EXECUTE` with the [Databricks SDK for Go](<../../23_Developers/sdk_go/_index.md>):

```go
_, err := w.Grants.Update(ctx, catalog.UpdatePermissions{
	SecurableType: "mcp_service",
	FullName:      "main.default.my_mcp",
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
        .setSecurableType("mcp_service")
        .setFullName("main.default.my_mcp")
        .setChanges(Arrays.asList(
            new PermissionsChange().setPrincipal("data-team").setAdd(Arrays.asList(Privilege.EXECUTE)))));
```
