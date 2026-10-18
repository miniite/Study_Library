---
id: "TOOLS/Databricks/MS_Learn/23_Developers/go_sql_driver/04_Authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL Driver for Go - Authentication

[← Connect with the `NewConnector` function](<03_Connect_with_the_NewConnector_func.md>) · [Query data →](<05_Query_data.md>) · section 4/8 of [Databricks SQL Driver for Go](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Demonstrates how to use the Databricks SQL Driver for Go, a Go library that allows you to run SQL commands on Databricks compute resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/go-sql-driver); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Databricks SQL Driver for Go supports the following Azure Databricks authentication types:

- [Databricks personal access token authentication](#auth-pat)
- [Microsoft Entra ID token authentication](#auth-entra)
- [OAuth user-to-machine (U2M) authentication](#auth-u2m)
- [OAuth machine-to-machine (M2M) authentication](#auth-m2m)

The Databricks SQL Driver for Go does not yet support the following Azure Databricks authentication types:

- [Authenticate with Azure managed identities](<../azure_mi/_index.md>)
- [Authenticate with Microsoft Entra service principals](<../azure_sp/_index.md>)
- [Authenticate with the Azure CLI](<../azure_cli/_index.md>)

### Databricks personal access token authentication

To use the Databricks SQL Driver for Go with Azure Databricks [personal access token authentication](<../pat/_index.md>), you must first create an Azure Databricks personal access token. For details on this step, see [Create personal access tokens for workspace users](<../pat/_index.md>).

To authenticate the Databricks SQL Driver for Go with a DSN connection string and the code example in [Connect with a DSN connection string](#dsn-connect-string), use the following DSN connection string syntax, where:

- `<personal-access-token>` is your Azure Databricks personal access token from the requirements.
- `<server-hostname>` is the **Server Hostname** value from the requirements.
- `<port-number>` is the **Port** value from the requirements, which is typically `443`.
- `<http-path>` is the **HTTP Path** value from the requirements.

You can also append one or more [Optional parameters](#optional-parameters) listed previously in this article.

```
token:<personal-access-token>@<server-hostname>:<port-number>/<http-path>
```

To authenticate the Databricks SQL Driver for Go with the `NewConnector` function, use the following code snippet and the code example in [Connect with the `NewConnector` function](#new-connector-function), which assumes that you have set the following environment variables:

- `DATABRICKS_SERVER_HOSTNAME`set to the **Server Hostname** value for your cluster or SQL warehouse.
- `DATABRICKS_HTTP_PATH`, set to **HTTP Path** value for your cluster or SQL warehouse.
- `DATABRICKS_TOKEN`, set to the Azure Databricks personal access token.

To set environment variables, see your operating system's documentation.

```go
connector, err := dbsql.NewConnector(
  dbsql.WithServerHostname(os.Getenv("DATABRICKS_SERVER_HOSTNAME")),
  dbsql.WithHTTPPath(os.Getenv("DATABRICKS_HTTP_PATH")),
  dbsql.WithPort(443),
  dbsql.WithAccessToken(os.Getenv("DATABRICKS_TOKEN")),
)
```

### Microsoft Entra ID token authentication

The Databricks SQL Driver for Go supports Microsoft Entra ID tokens for an Azure Databricks user or a Microsoft Entra ID service principal.

To create a Microsoft Entra ID access token, do the following:

- For an Azure Databricks user or a Microsoft Entra ID service principal, use the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli). See [Get Microsoft Entra ID tokens manually](<../aad_token_manual/_index.md>). To create a Microsoft Entra ID managed service principal, see [Service principals](<../../25_Administration/service_principals.md>).

  Microsoft Entra ID tokens have a default lifetime of about 1 hour. To create a new Microsoft Entra ID token, repeat this process.

  To authenticate the Databricks SQL Driver for Go with a DSN connection string and the code example in [Connect with a DSN connection string](#dsn-connect-string), use the following DSN connection string syntax, where:

  - `<microsoft-entra-id-token>` is your Microsoft Entra ID token.
  - `<server-hostname>` is the **Server Hostname** value from the requirements.
  - `<port-number>` is the **Port** value from the requirements, which is typically `443`.
  - `<http-path>` is the **HTTP Path** value from the requirements.

  You can also append one or more [Optional parameters](#optional-parameters) listed previously in this article.

  ```
  token:<microsoft-entra-id-token>@<server-hostname>:<port-number>/<http-path>
  ```

  To authenticate the Databricks SQL Driver for Go with the `NewConnector` function, use the following code snippet and the code example in [Connect with the `NewConnector` function](#new-connector-function), which assumes that you have set the following environment variables:

  - `DATABRICKS_SERVER_HOSTNAME`set to the **Server Hostname** value for your cluster or SQL warehouse.
  - `DATABRICKS_HTTP_PATH`, set to **HTTP Path** value for your cluster or SQL warehouse.
  - `DATABRICKS_TOKEN`, set to your Microsoft Entra ID token.

  To set environment variables, see your operating system's documentation.

  ```go
  connector, err := dbsql.NewConnector(
    dbsql.WithServerHostname(os.Getenv("DATABRICKS_SERVER_HOSTNAME")),
    dbsql.WithHTTPPath(os.Getenv("DATABRICKS_HTTP_PATH")),
    dbsql.WithPort(443),
    dbsql.WithAccessToken(os.Getenv("DATABRICKS_TOKEN")),
  )
  ```

### OAuth user-to-machine (U2M) authentication

Databricks SQL Driver for Go versions 1.5.0 and above support [OAuth user-to-machine (U2M) authentication](<../oauth_u2m/_index.md>).

To use the Databricks SQL Driver for Go with a DSN connection string and the code example in [Connect with a DSN connection string](#dsn-connect-string), use the following DSN connection string syntax, where:

- `<server-hostname>` is the **Server Hostname** value from the requirements.
- `<port-number>` is the **Port** value from the requirements, which is typically `443`.
- `<http-path>` is the **HTTP Path** value from the requirements.

You can also append one or more [Optional parameters](#optional-parameters) listed previously in this article.

```
<server-hostname>:<port-number>/<http-path>?authType=OauthU2M
```

To authenticate the Databricks SQL Driver for Go with the `NewConnector` function, you must first add the following to your `import` declaration:

```go
"github.com/databricks/databricks-sql-go/auth/oauth/u2m"
```

Then use the following code snippet and the code example in [Connect with the `NewConnector` function](#new-connector-function), which assumes that you have set the following environment variables:

- `DATABRICKS_SERVER_HOSTNAME`set to the **Server Hostname** value for your cluster or SQL warehouse.
- `DATABRICKS_HTTP_PATH`, set to **HTTP Path** value for your cluster or SQL warehouse.

To set environment variables, see your operating system's documentation.

```go
authenticator, err := u2m.NewAuthenticator(os.Getenv("DATABRICKS_SERVER_HOSTNAME"), 1*time.Minute)
if err != nil {
  panic(err)
}

connector, err := dbsql.NewConnector(
  dbsql.WithServerHostname(os.Getenv("DATABRICKS_SERVER_HOSTNAME")),
  dbsql.WithHTTPPath(os.Getenv("DATABRICKS_HTTP_PATH")),
  dbsql.WithPort(443),
  dbsql.WithAuthenticator(authenticator),
)
```

### OAuth machine-to-machine (M2M) authentication

Databricks SQL Driver for Go versions 1.5.2 and above support [OAuth machine-to-machine (M2M) authentication](<../oauth_m2m/_index.md>).

To use the Databricks SQL Driver for Go with OAuth M2M authentication, you must do the following:

1. Create an Azure Databricks service principal in your Azure Databricks workspace, and create an OAuth secret for that service principal.

   To create the service principal and its OAuth secret, see [Authorize service principal access to Azure Databricks with OAuth](<../oauth_m2m/_index.md>). Make a note of the service principal's **UUID** or **Application ID** value, and the **Secret** value for the service principal's OAuth secret.
2. Give that service principal access to your cluster or warehouse.

   To give the service principal access to your cluster or warehouse, see [Compute permissions](<../../18_Compute/clusters_manage/_index.md>) or [Manage a SQL warehouse](<../../18_Compute/create/_index.md>).

To authenticate the Databricks SQL Driver for Go with a DSN connection string and the code example in [Connect with a DSN connection string](#dsn-connect-string), use the following DSN connection string syntax, where:

- `<server-hostname>` is the **Server Hostname** value from the requirements.
- `<port-number>` is the **Port** value from the requirements, which is typically `443`.
- `<http-path>` is the **HTTP Path** value from the requirements.
- `<client-id>` is the service principal's **UUID** or **Application ID** value.
- `<client-secret>` is the **Secret** value for the service principal's OAuth secret.

You can also append one or more [Optional parameters](#optional-parameters) listed previously in this article.

```
<server-hostname>:<port-number>/<http-path>?authType=OAuthM2M&clientID=<client-id>&clientSecret=<client-secret>
```

To authenticate the Databricks SQL Driver for Go with the `NewConnector` function, you must first add the following to your `import` declaration:

```go
"github.com/databricks/databricks-sql-go/auth/oauth/m2m"
```

Then use the following code snippet and the code example in [Connect with the `NewConnector` function](#new-connector-function), which assumes that you have set the following environment variables:

- `DATABRICKS_SERVER_HOSTNAME`set to the **Server Hostname** value for your cluster or SQL warehouse.
- `DATABRICKS_HTTP_PATH`, set to **HTTP Path** value for your cluster or SQL warehouse.
- `DATABRICKS_CLIENT_ID`, set to the service principal's **UUID** or **Application ID** value.
- `DATABRICKS_CLIENT_SECRET`, set to the **Secret** value for the service principal's OAuth secret.

To set environment variables, see your operating system's documentation.

```go
authenticator := m2m.NewAuthenticator(
  os.Getenv("DATABRICKS_CLIENT_ID"),
  os.Getenv("DATABRICKS_CLIENT_SECRET"),
  os.Getenv("DATABRICKS_SERVER_HOSTNAME"),
)

connector, err := dbsql.NewConnector(
  dbsql.WithServerHostname(os.Getenv("DATABRICKS_SERVER_HOSTNAME")),
  dbsql.WithHTTPPath(os.Getenv("DATABRICKS_HTTP_PATH")),
  dbsql.WithPort(443),
  dbsql.WithAuthenticator(authenticator),
)
```
