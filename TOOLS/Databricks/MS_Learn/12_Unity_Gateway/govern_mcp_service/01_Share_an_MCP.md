---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_mcp_service/01_Share_an_MCP"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-mcp-service"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern an MCP - Share an MCP

[← overview](<_index.md>) · [Apply policies →](<02_Apply_policies.md>) · section 1/4 of [Govern an MCP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Govern an MCP in Unity Catalog with tool selection, policies, network access, privileges, rate limits, and monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-mcp-service](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-mcp-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Callers need `EXECUTE` on the MCP, `USE CATALOG` and `USE SCHEMA` on its parents, and assignment to the workspace. Tools can also require access to underlying data or resources. To share `main.default.my_mcp` with `data-team`, use an identity that can manage its permissions:

1. Open **Unity Gateway**, select **MCPs**, and open the MCP's **Permissions** tab.
2. Click **Grant**, select `data-team` and **EXECUTE**, then click **Grant**.
3. In Catalog Explorer, grant the group `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema.

End users don't need `USE CONNECTION`. Reserve it for MCP authors and administrators because it permits direct use of the connection outside the MCP's tool selection and policies. For automation, see [Grant access programmatically](<../mcp_service_reference/05_Grant_access.md#grant-access>).

To grant access to a Databricks-provided MCP, a metastore admin must first grant themselves `MANAGE` on the `system.ai` schema. These MCPs can inherit a default `EXECUTE` grant on `system.ai`. To restrict them, review those broad grants and follow [Govern models and MCPs with GRANT policies](<../govern_access_to_models_with_grant_policies/_index.md>).

## Choose available tools

Registered MCPs expose all server tools by default. During [registration](<../register_mcp_service.md#create-an-mcp-service>), under **Tools**:

- Choose **Select manually** to select individual tools.
- Choose **Advanced** to enter exact names or prefixes such as `get_*`.
- Leave **Automatically include tools added to this server in the future** off if new tools must be reviewed first.

Exclusion patterns such as `!delete_*` aren't supported.

Unselected tools don't appear in `tools/list`, and calls to them return `Tool not allowed by MCP service configuration.`

To change tool selection later, [update the MCP configuration](<../mcp_service_reference/_index.md>) with `config.include_tool_selectors`. An empty list exposes all tools.
