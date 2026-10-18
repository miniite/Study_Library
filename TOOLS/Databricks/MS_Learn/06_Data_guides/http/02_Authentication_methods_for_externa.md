---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/http/02_Authentication_methods_for_externa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/http"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to external HTTP services - Authentication methods for external services

[← Region availability + Requirements](<01_Region_availability_Requirements.md>) · [Create a connection to the external service →](<03_Create_a_connection_to_the_externa.md>) · section 2/6 of [Connect to external HTTP services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to create a Unity Catalog connection to an external HTTP service and send authenticated requests from Azure Databricks using the HTTP connection proxy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/http](https://learn.microsoft.com/en-us/azure/databricks/query-federation/http); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Bearer token

A bearer token is a simple token-based authentication mechanism where a token is issued to a client and used to access resources without requiring additional credentials. The token is included in the request header and grants access as long as it is valid.

OAuth Machine-to-Machine

OAuth Machine-to-Machine (M2M) authentication is used when two systems or applications communicate without direct user involvement. Tokens are issued to a registered machine client, which uses its own credentials to authenticate. This is ideal for server-to-server communication, microservices, and automation tasks where no user context is needed. Databricks recommends using OAuth Machine-to-Machine when it is available over OAuth User-to-Machine Shared.

OAuth User-to-Machine Shared

OAuth User-to-Machine Shared authentication allows a single user identity to authenticate and share the same set of credentials across multiple clients or users. All users share the same access token. This approach is suitable for shared devices or environments where a consistent user identity is sufficient, but it reduces individual accountability and tracking. In cases where identity login is required, select User-to-Machine Shared. Databricks recommends using OAuth Machine-to-Machine when it is available over OAuth User-to-Machine Shared.

Dynamic Client Registration (DCR)

Dynamic Client Registration (DCR) uses the [RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591) protocol to automatically discover OAuth endpoints and register a client with the external service. You provide only the host URL, and Databricks handles the rest — discovering the authorization server, registering OAuth credentials, and managing per-user consent flows. Each user is prompted to authorize on first use, enabling individual access control and accountability. The external service must support OAuth 2.0 DCR and expose OAuth metadata endpoints for automatic discovery.

OAuth User-to-Machine Per User

OAuth User-to-Machine Per User authentication allows each user identity to authenticate and use its own credentials to access resources. Each user is issued a unique access token, enabling individual access control, auditing, and accountability. This method is suitable when user-specific data access is required and when accessing external services on behalf of the individual user.

### External services must comply with OAuth 2.0 specifications

HTTP connections that use OAuth must connect to services that comply with the official [OAuth 2.0 specification](https://datatracker.ietf.org/doc/html/rfc6750#section-4) for how they handle and return access token data. This means that the service’s responses must use the exact field names and data formats described in the specification, such as `access_token`, `expires_in`, and so on.

If you have problems connecting to an external service using OAuth 2.0, check that the service’s responses follow these requirements.

### Managed OAuth providers

For select providers, Azure Databricks manages the OAuth credentials in the backend, so you don't register your own OAuth app. When you create the connection, select **OAuth User to Machine Per User** and choose the provider. For the consolidated list of supported providers, their configuration notes, and their scopes, see [Services with managed OAuth support](<../../12_Unity_Gateway/managed_oauth.md#services-with-managed-oauth-support>). To connect an agent to one of these providers as an MCP server, register an [MCP Service](<../../12_Unity_Gateway/register_mcp_service.md>), which uses a connection like this to manage authentication.
