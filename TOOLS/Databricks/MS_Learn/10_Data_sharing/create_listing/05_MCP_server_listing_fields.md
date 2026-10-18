---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_listing/05_MCP_server_listing_fields"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Marketplace listing - MCP server listing fields

[← Fill out listing fields and options](<04_Fill_out_listing_fields_and_option.md>) · [overview ↑](<_index.md>) · section 5/5 of [Create a Marketplace listing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to create shares and Databricks Marketplace listings for your data products, including datasets, MCP server, and Git repository listings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing](https://learn.microsoft.com/en-us/azure/databricks/marketplace/create-listing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Model Context Protocol (MCP) servers are tools and APIs that agents can use to interact with external systems. You can list MCP servers under the "AI" product category in Marketplace to make them discoverable to AI engineers who are building agents.

When creating an MCP server listing, complete the same basic listing fields as for dataset listings, plus the following MCP-specific fields:

| **Field name** | **Description** |
| --- | --- |
| Authentication type | Specify the authentication method your MCP server requires:   - **Bearer token**: For API key or token-based authentication. - **OAuth User to Machine Per User**: For per-user OAuth 2.0 authentication. Requires token and authorization endpoints. - **OAuth Machine to Machine (Client Credentials)**: For OAuth 2.0 authentication shared by all users of the installed MCP server. Requires a token endpoint. - **Dynamic Client Registration**: For per-user OAuth 2.0 authentication when your MCP server supports dynamic client registration. Azure Databricks discovers the OAuth endpoints and registers a client when a consumer installs the MCP server. |
| Host | The hostname or domain where your MCP server is accessible. |
| Port | The network port number that your MCP server listens on. |
| Base path (Optional) | The URL path prefix for your MCP server's API endpoints. Leave blank if your MCP server is hosted at the root path. |
| Tag (Optional) | A version identifier or release tag for your MCP server. |
| Token endpoint *(OAuth User to Machine Per User and OAuth Machine to Machine only)* | The OAuth 2.0 authorization server endpoint used to obtain access tokens. |
| Authorization endpoint *(OAuth User to Machine Per User only)* | The OAuth 2.0 authorization server endpoint used to get authorization codes. Consumers are redirected to this endpoint to authenticate and authorize access to your MCP server. |
| OAuth scope *(OAuth authentication types only, optional)* | The OAuth 2.0 permissions scope that defines what resources and operations consumers can access. |
| OAuth credential exchange method *(OAuth User to Machine Per User only)* | How OAuth 2.0 credentials are exchanged. |

For Dynamic Client Registration, don't specify token or authorization endpoints. Your external MCP server must support OAuth 2.0 Dynamic Client Registration and expose OAuth metadata endpoints for automatic discovery. Consumers don't enter a client ID or client secret during installation. Each user authorizes access after installation using the MCP Service page. For more information about Dynamic Client Registration, see [Create a connection to the external service](<../../06_Data_guides/http/_index.md>).

## Analyze consumer activity using system tables (Public Preview) and dashboards

If you have [system tables](<../../25_Administration/system_tables/_index.md>) enabled in your account, you can use the Marketplace system tables to analyze consumer activity on your listings. For more information, see [Marketplace system tables reference](<../../25_Administration/marketplace.md>).

You can also use the Provider Analytics Dashboard to monitor listing views, requests, and installs. The dashboard pulls data from the system tables. See [Monitor listing usage metrics using dashboards](<../manage_requests_provider.md#dashboard>).

## Resource quotas

Unity Catalog enforces resource quotas on all securable objects, including Marketplace listings per metastore and providers per account. These quotas are listed in [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits). If you expect to exceed these resource limits, contact your Azure Databricks account team.

You can monitor your quota usage using the Unity Catalog resource quotas APIs. See [Monitor your usage of Unity Catalog resource quotas](https://learn.microsoft.com/en-us/azure/databricks/resources/manage-resource-quotas).

## Additional resources

- [Manage requests for your data product in Databricks Marketplace](<../manage_requests_provider.md>)
- [Manage existing Databricks Marketplace listings](<../manage_listings.md>)
