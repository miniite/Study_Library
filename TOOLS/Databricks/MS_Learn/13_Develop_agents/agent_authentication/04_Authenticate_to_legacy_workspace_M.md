---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_authentication/04_Authenticate_to_legacy_workspace_M"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for agents - Authenticate to legacy workspace MCP endpoints

[← User authorization](<03_User_authorization.md>) · [Authenticate to MCP Services →](<05_Authenticate_to_MCP_Services.md>) · section 4/5 of [Authentication for agents](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Configure app authorization and user authorization for agents deployed on Databricks Apps, including service principals and OBO scopes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/agent-authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Legacy workspace MCP endpoints](<../../12_Unity_Gateway/built_in_mcp_services/03_Legacy_workspace_endpoints.md#legacy-workspace-endpoints>) expose AI Search indexes and Unity Catalog functions as tools through URLs of the form `https://<workspace>/api/2.0/mcp/ai-search/<catalog>/<schema>` and `https://<workspace>/api/2.0/mcp/functions/<catalog>/<schema>`. The previous `/api/2.0/mcp/vector-search/` URL prefix continues to work for backwards compatibility.

To authenticate, grant the agent's service principal (or the user, if using user authorization) access to every downstream resource in those schemas.

For example, if your agent uses the following MCP server URLs:

- `https://<your-workspace>/api/2.0/mcp/ai-search/prod/customer_support`
- `https://<your-workspace>/api/2.0/mcp/ai-search/prod/billing`
- `https://<your-workspace>/api/2.0/mcp/functions/prod/billing`

You must grant access to every AI Search index in `prod.customer_support` and `prod.billing`, and every Unity Catalog function in `prod.billing`.

### Workspace UI

Add each index and function as a resource under **App resources**. Follow the same steps as [Grant permissions to other Databricks resources](#grant-permissions-to-other-databricks-resources).

### Declarative Automation Bundles

1. Add one `uc_securable` entry per index and per function under your app's `resources` list:

   ```yaml
   resources:
     apps:
       my_agent:
         resources:
           - name: 'support-index'
             uc_securable:
               securable_full_name: 'prod.customer_support.tickets_index'
               securable_type: 'TABLE'
               permission: 'SELECT'

           - name: 'billing-index'
             uc_securable:
               securable_full_name: 'prod.billing.invoices_index'
               securable_type: 'TABLE'
               permission: 'SELECT'

           - name: 'refund-function'
             uc_securable:
               securable_full_name: 'prod.billing.process_refund'
               securable_type: 'FUNCTION'
               permission: 'EXECUTE'
   ```
2. Redeploy the bundle:

   ```bash
   databricks bundle deploy
   databricks bundle run my_agent
   ```
