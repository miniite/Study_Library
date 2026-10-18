---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/authentication_networking"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/authentication-networking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MCP authentication and networking

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/authentication-networking)

<!-- explainer:start -->
> **From Microsoft Learn** - Sign in to Databricks, configure an OAuth client, and check network access when connecting an agent to MCPs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/authentication-networking](https://learn.microsoft.com/en-us/azure/databricks/agents/mcp-tools/authentication-networking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For step-by-step setup, use your [coding agent's guide](<coding_agent_supported_agents.md>) or the [Python quickstart](<../13_Develop_agents/use_mcp_tools/_index.md>). Use this page to check shared authentication requirements and network access.

## Sign in to Azure Databricks

Use your Azure Databricks user account for interactive work, or a service principal for an agent that runs unattended. Follow the setup for your agent:

| Use case | Recommended setup |
| --- | --- |
| Coding agents | Use the [Unity Gateway CLI](<coding_agent_quickstart.md>). It handles sign-in and refreshes credentials. |
| Local Python development | Use [Databricks CLI sign-in](<../13_Develop_agents/use_mcp_tools/_index.md>). |
| Other interactive MCP clients | Configure [OAuth](#connect-oauth) with a registered client ID. |
| Unattended agents | Use a service principal with [OAuth machine-to-machine (M2M)](<../23_Developers/oauth_m2m/_index.md>). For agents on Databricks Apps, see [Agent authentication](<../13_Develop_agents/agent_authentication/_index.md>). |

The user or service principal needs [permission to call the MCP](<govern_mcp_service/_index.md>). If a tool asks you to sign in to an external provider, follow [External services setup](<built_in_mcp_services/_index.md>).

For local testing, Databricks-provided and registered MCPs, and legacy workspace endpoints, accept a [personal access token](<../23_Developers/pat/_index.md>) in the `Authorization: Bearer <token>` header. Keep tokens out of source control. Servers hosted on Databricks Apps require OAuth and do not accept personal access tokens.

### Configure a custom OAuth client

Use this when your client requires its own OAuth app. The [Claude Code](<coding_agent_claude/01_Prerequisites_Claude_Code.md#add-mcp-tools>) and [Codex](<coding_agent_codex/03_Add_MCP_tools.md#add-mcp-tools>) guides include their client-specific settings.

1. Get the exact redirect URL from your client, including its host, port, and path.
2. Have an account admin open **Settings** in the [account console](https://accounts.azuredatabricks.net), select **App connections**, and click **Add connection**.
3. Enter a name, add the redirect URL, and select the scopes for your server:

   | Server | URL | Scope |
   | --- | --- | --- |
   | Provided or registered MCP | `https://<workspace-hostname>/ai-gateway/mcp-services/<catalog>.<schema>.<service>` | `ai-gateway` |
   | Server on Databricks Apps | `https://<app-url>/mcp` | Include the app's [user authorization scopes](<../19_Apps/auth/02_User_authorization.md#user-authorization>). You also need **CAN USE** on the app. |
   | Workspace MCP endpoint (legacy) | The URL on the [server's page](<built_in_mcp_services/03_Legacy_workspace_endpoints.md#legacy-workspace-endpoints>) | Use the scopes listed for that server. |
4. Choose whether to generate a client secret:

   - **Desktop or CLI client (public client):** Clear **Generate a client secret**.
   - **Server-side client that securely stores secrets (confidential client):** Leave **Generate a client secret** selected.
5. Save the connection and copy the **Client ID**. If you generated a client secret, copy that value too.
6. Enter the server URL and client credentials in your MCP client. Use **Streamable HTTP**, request the server's scope and `offline_access` for refresh tokens, and sign in.

See [Create an OAuth app](<../24_Technology_partners/enable_disable_oauth.md#enable-custom-app-ui>) for UI and CLI options. Changes can take up to 30 minutes to take effect. Azure Databricks MCP endpoints don't support dynamic client registration, so use a client that accepts a preconfigured client ID.

## Network access

Check access from the client to the workspace and from the workspace to the external server.

### Client to workspace

MCP requests must be allowed by your workspace's inbound network controls. If [workspace IP access lists](<../26_Security_compliance/ip_access_list_workspace.md>) are enabled, ask an admin to allow the public IP addresses where the requests originate:

| Where the MCP client runs | Addresses to allow |
| --- | --- |
| On your computer, such as Claude Code, Codex CLI, or Cursor | Your network's public outbound IP. If traffic goes through a corporate VPN or proxy, use that network's outbound IP. Your network administrator can provide it. |
| In a hosted service, such as a Claude connector or ChatGPT | The provider's published outbound IP ranges. See [Claude's outbound IPs](https://docs.anthropic.com/en/api/ip-addresses) and [ChatGPT's outbound IPs](https://openai.com/chatgpt-actions.json). |

For hosted clients, browser sign-in comes from your network, while MCP calls come from the provider's servers. Both must be allowed. For example, signing in successfully from your corporate VPN does not mean ChatGPT can reach your MCP.

If your organization also uses [context-based ingress controls](<../26_Security_compliance/context_based_ingress/_index.md>), the requests must satisfy those policies too. [Account IP access lists](<../26_Security_compliance/ip_access_list_account.md>) apply to account console and account API access, such as an admin creating an OAuth app.

### Workspace to external MCP server

Calls to external MCP providers through Unity Gateway use the workspace's serverless compute plane. This applies to registered external servers and [Databricks-provided MCPs for external services](<built_in_mcp_services/_index.md>).

If your [serverless network policy](<../26_Security_compliance/network_policies.md>) uses **Restricted access**, add the server's fully qualified domain name (FQDN) to **Allowed domains**. Start with the host on the MCP's Unity Catalog connection. Check `system.access.outbound_network` for additional blocked destinations. See [Manage network policies](<../26_Security_compliance/manage_network_policies/_index.md>) and [Outbound network logs](<../25_Administration/network.md>).

- A Unity Catalog connection does not automatically allow its destination.
- **Full access** is the serverless network policy's mode for allowing outbound internet connections by default. Explicitly blocked domains remain denied. For example, a policy that blocks `mcp.example.com` prevents calls to that MCP server. Ask an admin to review the policy's [blocked destinations](<../26_Security_compliance/manage_network_policies/_index.md>).
- To test MCP traffic in dry-run mode, select **All products**. The **Databricks SQL** and **AI model serving** options do not put MCP traffic in dry-run.

### Private connectivity

To reach an MCP server in your cloud network, choose how Azure Databricks serverless compute connects to it:

- **Private endpoint:** Use Private Link to keep traffic on a private connection. An account admin adds a private endpoint rule for the server's domain to a network connectivity configuration (NCC) attached to your workspace. Your cloud administrator approves the endpoint connection. See [Configure private connectivity](<../26_Security_compliance/pl_to_internal_network.md>).
- **Public endpoint with a firewall:** Configure the server's firewall to allow Azure Databricks serverless outbound IPs for your workspace's cloud and region. These IPs are shared across Azure Databricks customers, so keep authentication enabled on the server. See [Find the outbound IPs and configure your firewall](<../26_Security_compliance/serverless_firewall_config/_index.md>).

Domains added to private endpoint rules are automatically allowed by network policies, so you don't need to add them separately to **Allowed domains**. For a public endpoint, follow the [network policy setup above](#allow-destinations).
