---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/http/03_Create_a_connection_to_the_externa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/http"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to external HTTP services - Create a connection to the external service

[← Authentication methods for external services](<02_Authentication_methods_for_externa.md>) · [Forward requests through the HTTP connection proxy →](<04_Forward_requests_through_the_HTTP.md>) · section 3/6 of [Connect to external HTTP services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to create a Unity Catalog connection to an external HTTP service and send authenticated requests from Azure Databricks using the HTTP connection proxy.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/http](https://learn.microsoft.com/en-us/azure/databricks/query-federation/http); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

First, create a Unity Catalog connection to the external service that specifies a path and credentials to access the service.

Benefits of using a Unity Catalog connection include the following:

- **Secure credential management:** Secrets and tokens are securely stored and managed in Unity Catalog, ensuring they are never exposed to users.
- **Granular access control:** Unity Catalog allows fine-grained control over who can use or manage connections with the `USE CONNECTION` and `MANAGE` privileges.
- **Host-specific token enforcement:** Tokens are restricted to the `host_name` specified during connection creation, ensuring they cannot be used with unauthorized hosts.

**Permissions required:** Metastore admin or user with the `CREATE CONNECTION` privilege.

Create a connection using one of the following methods:

- Use the Catalog Explorer UI.
- Execute the `CREATE CONNECTION` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.
- Use the Databricks REST API or the Databricks CLI to create a connection. See [POST /api/2.1/unity-catalog/connections](https://docs.databricks.com/api/workspace/connections/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

### Catalog Explorer

Use the Catalog Explorer UI to create a connection.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add** icon and select **Create a connection** from the menu.
3. Click **Create connection**.
4. Enter a user-friendly **Connection name**.
5. Select a **Connection type** of **HTTP**.
6. Select an **Auth type** from the following options:

   - **Bearer token**
   - **Dynamic Client Registration**
   - **OAuth Machine to Machine**
   - **OAuth User to Machine Shared**
   - **OAuth User to Machine Per User**
     - Choose **Manual Configuration** to enter your own OAuth credentials. To have Databricks manage the OAuth credentials for a supported provider, see [Managed OAuth providers](#managed-oauth-providers).
7. On the **Authentication** page, enter the following connection properties for the HTTP connection.

   Bearer token properties

   For a bearer token:

   | Property | Description | Example value |
   | --- | --- | --- |
   | **Host** | The base URL of your Databricks workspace or deployment. | `https://databricks.com` |
   | **Port** | The network port used for the connection, typically `443` for HTTPS. | `443` |
   | **Bearer Token** | The authentication token used to authorize API requests. | `bearer-token` |
   | **Base Path** | The root path for API endpoints. | `/api/` |

   Dynamic Client Registration properties

   For Dynamic Client Registration:

   | Property | Description |
   | --- | --- |
   | **Host** | The HTTPS URL of the external service. Databricks uses this URL to discover the OAuth authorization server and register a client automatically. |
   | **Port** | The network port used for the connection, typically `443` for HTTPS. |
   | **Base Path** | The root path for API endpoints. |
   | **OAuth scope** | (Optional) Scope to grant during user authorization. Expressed as a list of space-delimited, case-sensitive strings. If omitted, the server determines the default scopes. |

   OAuth Machine-to-Machine properties

   For OAuth Machine-to-Machine:

   | Property | Description |
   | --- | --- |
   | **Client ID** | Unique identifier for the application you created. |
   | **Client secret** | Secret or password generated for the application that you created. |
   | **OAuth scope** | Scope to grant during user authorization. The scope parameter is expressed as a list of space-delimited, case-sensitive strings. For example: `channels:read channels:history chat:write` |
   | **Token endpoint** | Used by the client to obtain an access token by presenting its authorization grant or refresh token. Usually in the format: `https://authorization-server.com/oauth/token` |

   OAuth User-to-Machine Shared properties

   For OAuth User-to-Machine Shared:

   - You will be prompted to sign in using your OAuth credentials. The credentials you use will be shared by anyone that uses this connection. Some providers require an allowlist for the redirect URL, please include `<databricks_workspace_url>/login/oauth/http.html` as the redirect URL allowlist. Example: `https://databricks.com/login/oauth/http.html`

   | Property | Description |
   | --- | --- |
   | **Client ID** | Unique identifier for the application you created. |
   | **Client secret** | Secret or password generated for the application that you created. |
   | **OAuth scope** | Scope to grant during user authorization. The scope parameter is expressed as a list of space-delimited, case-sensitive strings. For example: `channels:read channels:history chat:write` |
   | **Authorization endpoint** | Used to authenticate with the resource owner via user-agent redirection. Usually in the format: `https://authorization-server.com/oauth/authorize` |
   | **Token endpoint** | Used by the client to obtain an access token by presenting its authorization grant or refresh token. Usually in the format: `https://authorization-server.com/oauth/token` |

   OAuth User-to-Machine Per User properties

   For OAuth User-to-Machine Per User:

   - Each user will be prompted to sign in using their individual OAuth credentials the first time they use the HTTP connection. Some providers require an allowlist for the redirect URL, please include `<databricks_workspace_url>/login/oauth/http.html` as the redirect URL allowlist. Example: `https://databricks.com/login/oauth/http.html`

   | Property | Description |
   | --- | --- |
   | **Client ID** | Unique identifier for the application you created. Used by the authorization server to identify the client application during the OAuth flow. |
   | **Client secret** | Secret or password generated for the application that you created. It is used to authenticate the client application when exchanging authorization codes for tokens and must be kept confidential. |
   | **OAuth scope** | Scope to grant during user authorization. Expressed as a list of space-delimited, case-sensitive strings defining the permissions the application requests. For example: `channels:read channels:history chat:write` |
   | **Authorization endpoint** | Endpoint used to authenticate the resource owner via user-agent redirection and obtain authorization. Usually in the format: `https://authorization-server.com/oauth/authorize` The client directs the user to this endpoint to log in and consent to permissions. |
   | **Token endpoint** | Endpoint used by the client to exchange an authorization grant (such as an authorization code) or refresh token for an access token. Usually in the format: `https://authorization-server.com/oauth/token` |
   | **Oauth credential exchange method** | Providers require different methods for passing OAuth client credentials during token exchange. Select one of the following options:  - **header\_and\_body**: Places credentials in both the authorization header and request body (default). - **body\_only**: Places credentials only in the request body without an authorization header. - **header\_only**: Places credentials only in the authorization header (for providers like OKTA). |
8. Click **Create connection**.

### SQL

Use the `CREATE CONNECTION` SQL command to create a connection.

Note

You cannot use the SQL command to create a connection that uses **OAuth Machine-to-User Shared**. Instead, see the Catalog Explorer UI instructions.

To create a new connection using a **Bearer token**, run the following command in a notebook or the Databricks SQL query editor:

```sql
CREATE CONNECTION <connection-name> TYPE HTTP
OPTIONS (
  host '<hostname>',
  port '<port>',
  base_path '<base-path>',
  bearer_token '<bearer-token>'
);
```

Databricks recommends using [secrets](<../../26_Security_compliance/secrets/_index.md>) instead of plaintext strings for sensitive values like credentials. For example:

```sql
CREATE CONNECTION <connection-name> TYPE HTTP
OPTIONS (
  host '<hostname>',
  port '<port>',
  base_path '<base-path>',
  bearer_token secret ('<secret-scope>','<secret-key-password>')
)
```

To create a new connection using **OAuth Machine-to-Machine**, run the following command in a notebook or the Databricks SQL query editor:

```sql
CREATE CONNECTION <connection-name> TYPE HTTP
OPTIONS (
  host '<hostname>',
  port '<port>',
  base_path '<base-path>',
  client_id '<client-id>',
  client_secret '<client-secret>',
  oauth_scope '<oauth-scope1> <oauth-scope-2>',
  token_endpoint '<token-endpoint>'
)
```

## Share Unity Catalog connection

Grant `USE CONNECTION` privileges to identity principals that need to use the connection:

1. In your workspace, go to **Catalog** > **Connections** > Your connection > **Permissions**.
2. Grant identities appropriate access to the Unity Catalog connection.
