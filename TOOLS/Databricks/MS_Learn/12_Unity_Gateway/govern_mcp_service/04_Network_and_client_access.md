---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_mcp_service/04_Network_and_client_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-mcp-service"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern an MCP - Network and client access

[← Monitor usage](<03_Monitor_usage.md>) · [overview ↑](<_index.md>) · section 4/4 of [Govern an MCP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Govern an MCP in Unity Catalog with tool selection, policies, network access, privileges, rate limits, and monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-mcp-service](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-mcp-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use network rules to control connectivity and OAuth client settings to manage client access.

### External destinations

For outbound network rules and private endpoints, follow [Workspace to external MCP server](<../authentication_networking.md#allow-destinations>) and [Private connectivity](<../authentication_networking.md#private-connectivity>).

### Client access

An account admin can [enable or disable a dedicated OAuth client](<../../24_Technology_partners/enable_disable_oauth.md#enable-custom-app-ui>) from **App connections** in account settings. Disabling it affects that OAuth client account-wide. Clients configured through the Unity Gateway CLI use a Databricks CLI login instead of a dedicated OAuth app.

To restrict a specific agent's calls, use the [policy example](#restrict-a-tool) above. It requires on-behalf-of calls carrying the agent's OAuth client ID. For inbound IP restrictions, see [Workspace IP access lists](<../../26_Security_compliance/ip_access_list_workspace.md>).

## Update or delete an MCP

You need ownership or `MANAGE` on the MCP, plus `USE CATALOG` and `USE SCHEMA` on its parents. Open the MCP from the **MCPs** page or Catalog Explorer:

- **Update:** Edit its configuration and save. The MCP name cannot be changed.
- **Delete:** Open the three-dot menu and select **Delete**. Clients using its URL can no longer call it.

For automation, see [Update an MCP](<../mcp_service_reference/_index.md>) or [Delete an MCP](<../mcp_service_reference/_index.md>).
