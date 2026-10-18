---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_authentication/05_Authenticate_to_MCP_Services"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for agents - Authenticate to MCP Services

[← Authenticate to legacy workspace MCP endpoints](<04_Authenticate_to_legacy_workspace_M.md>) · [overview ↑](<_index.md>) · section 5/5 of [Authentication for agents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Configure app authorization and user authorization for agents deployed on Databricks Apps, including service principals and OBO scopes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The previous section covers managed MCP servers, which expose your own Unity Catalog data and functions. **MCP Services** are different: they cover external MCP servers you register and the built-in `system.ai.*` services (such as `system.ai.google_calendar`) that Azure Databricks provides for third-party SaaS tools. Both kinds are invoked through Unity Gateway at `https://<workspace>/ai-gateway/mcp-services/<catalog>.<schema>.<mcp-service>`, and both authenticate the same way.

Each MCP Service is its own Unity Catalog securable, so you grant access one service at a time.

### Grant the caller access to the service

To invoke a service, the caller needs `EXECUTE` on that service, plus `USE CATALOG` and `USE SCHEMA` on its parent catalog and schema. `EXECUTE` alone is not enough, because Unity Catalog also checks the parent chain (see [Grant access to teammates](<../../12_Unity_Gateway/govern_mcp_service/_index.md>)).

For built-in `system.ai.*` services, account users already hold these privileges by default, so you usually don't need to grant anything.

For a service in your own catalog and schema, grant the caller yourself: the app's service principal for app-identity access, or the calling user or group for on-behalf-of access. Use the **Permissions** tab in Catalog Explorer, or the REST API (substitute your own `<catalog>.<schema>.<service>`):

```bash
databricks api patch "/api/2.1/unity-catalog/permissions/mcp_service/<catalog>.<schema>.<service>" \
  --json '{ "changes": [ { "principal": "data-team", "add": ["EXECUTE"] } ] }'
databricks api patch "/api/2.1/unity-catalog/permissions/catalog/<catalog>" \
  --json '{ "changes": [ { "principal": "data-team", "add": ["USE_CATALOG"] } ] }'
databricks api patch "/api/2.1/unity-catalog/permissions/schema/<catalog>.<schema>" \
  --json '{ "changes": [ { "principal": "data-team", "add": ["USE_SCHEMA"] } ] }'
```

### Forward the user's token for on-behalf-of access

On-behalf-of access runs each call as the calling user, so the app must be allowed to forward that user's token to Unity Gateway. Enable this by adding the `ai-gateway` user API scope: declare `user_api_scopes: [ai-gateway]` on the app resource (see [Add scopes to an app](<../../19_Apps/auth/02_User_authorization.md#add-scopes-to-an-app>)), then call the service with the per-user client (`get_user_workspace_client()`) from [Run agents on Databricks Apps using the legacy agent server](<../author_agent/_index.md>).

The first time each user calls the service, they must authorize it. Until they do, the call returns JSON-RPC error `-32042` with a login `url` in `error.data.elicitations[]`. Surface that link so the user can authorize in-app, or have them open the service in Catalog Explorer and click **Login**.

Note

To manage MCP Service grants with Declarative Automation Bundles, use the MCP Service resource's `grants` block. These grants are separate from the app's resource declarations. See [Grant access programmatically](<../../12_Unity_Gateway/mcp_service_reference/05_Grant_access.md#grant-access>) for REST API and bundle examples.

Custom MCP servers hosted as their own Databricks apps (app names prefixed with `mcp-`) are not yet supported as bundle resources. Grant the agent's service principal `Can Use` on the MCP server app manually with `databricks apps update-permissions`. See the [custom-mcp-server skill](https://github.com/databricks/app-templates/blob/main/.claude/skills/add-tools-openai/examples/custom-mcp-server.md) in the agent templates repository.

## Next steps

- [Author an agent and deploy it on Databricks Apps](<../author_agent/_index.md>)
- [Manage Databricks apps using Declarative Automation Bundles](<../../23_Developers/apps_tutorial/_index.md>)
- [Configure authorization in a Databricks app](<../../19_Apps/auth/_index.md>)
- [Add resources to a Databricks app](<../../19_Apps/resources.md>)
- [app resource reference](<../../23_Developers/resources/_index.md>)
