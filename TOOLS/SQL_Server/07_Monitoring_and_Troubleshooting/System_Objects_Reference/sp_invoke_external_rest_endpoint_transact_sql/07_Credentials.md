---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sp_invoke_external_rest_endpoint_transact_sql/07_Credentials"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.sp_invoke_external_rest_endpoint (Transact-SQL) - Credentials

[← Throttling](<06_Throttling.md>) · [Remarks →](<08_Remarks.md>) · section 7/11 of [sys.sp_invoke_external_rest_endpoint (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - The sp_invoke_external_rest_endpoint stored procedure invokes an HTTPS REST endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some REST endpoints require authentication in order to be properly invoked. Authentication can usually be done by passing some specific key-value pairs in the query string or in the HTTP headers set with the request.

It's possible to use `DATABASE SCOPED CREDENTIAL` to securely store authentication data (like a Bearer token for example) to be used by `sp_invoke_external_rest_endpoint` to call a protected endpoint. When creating the `DATABASE SCOPED CREDENTIAL`, use the `IDENTITY` parameter to specify what authentication data is passed to the invoked endpoint and how. `IDENTITY` supports four options:

- `HTTPEndpointHeaders`: send specified authentication data using the **Request Headers**
- `HTTPEndpointQueryString`: send specified authentication data using the **Query String**
- `Managed Identity`: send the System Assigned **Managed Identity** using the request headers
- `Shared Access Signature`: provide limited delegated access to resources via a **signed URL** (Also referred to as SAS)

The created `DATABASE SCOPED CREDENTIAL` can be used via the *@credential* parameter:

```sql
EXECUTE sp_invoke_external_rest_endpoint
    @url = N'https://<APP_NAME>.azurewebsites.net/api/<FUNCTION_NAME>?key1=value1',
    @credential = [https://<APP_NAME>.azurewebsites.net/api/<FUNCTION_NAME>];
```

**Request Headers**

With this `IDENTITY` value, the `DATABASE SCOPED CREDENTIAL` is added to the request headers. The key-value pair containing the authentication information must be provided via the `SECRET` parameter using a flat JSON format. For example:

```sql
CREATE DATABASE SCOPED CREDENTIAL [https://<APP_NAME>.azurewebsites.net/api/<FUNCTION_NAME>]
WITH IDENTITY = 'HTTPEndpointHeaders', SECRET = '{"x-functions-key":"<your-function-key-here>"}';
```

**Query String**

With this `IDENTITY` value, the `DATABASE SCOPED CREDENTIAL` is added to the query string. The key-value pair containing the authentication information must be provided via the `SECRET` parameter using a flat JSON format. For example:

```sql
CREATE DATABASE SCOPED CREDENTIAL [https://<APP_NAME>.azurewebsites.net/api/<FUNCTION_NAME>]
WITH IDENTITY = 'HTTPEndpointQueryString', SECRET = '{"code":"<your-function-key-here>"}';
```

**Managed Identity**

- **Password** offers authentication with Microsoft Entra credentials
- **Universal with MFA** adds multi-factor authentication
- **Integrated** uses federation providers like [Active Directory Federation Services](https://learn.microsoft.com/en-us/windows-server/identity/active-directory-federation-services) (ADFS) to enable Single Sign-On (SSO) experiences
- **Service Principal** enables authentication from Azure applications
- **Managed Identity** enables authentication from applications assigned Microsoft Entra identities

With this `IDENTITY` value, the authentication information for the `DATABASE SCOPED CREDENTIAL` is taken from the system-assigned managed identity of the logical server in which the database resides, and is passed in the request headers. The `SECRET` must be set to the `APP_ID` (or `CLIENT_ID`) used to configure Microsoft Entra authentication of the called endpoint. For an example, see [Configure your App Service or Azure Functions app to use Microsoft Entra sign-in](https://learn.microsoft.com/en-us/azure/app-service/configure-authentication-provider-aad).

```sql
CREATE DATABASE SCOPED CREDENTIAL [https://<APP_NAME>.azurewebsites.net/api/<FUNCTION_NAME>]
WITH IDENTITY = 'Managed Identity', SECRET = '{"resourceid":"<APP_ID>"}';
```

Both system-assigned and user-assigned managed identities are supported:

- If there's at least one user-assigned managed identity, the defined primary identity is used for authentication when using a managed identity-based database scoped credential.

- If there's no user-assigned managed identity assigned, then the system-assigned managed identity is used, if it's enabled, for authentication when using a managed identity-based database scoped credential.

- If both user-assigned and system-assigned managed identities are defined, the user-assigned managed identity is used.

- If there's more than one user-assigned managed identity assigned, only the primary identity is used.

#### Managed Identity and SQL Server 2025

To use [Managed Identity](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) for authentication on SQL Server 2025 (17.x), you must enable the option by using `sp_configure` with a user that is [granted the ALTER SETTINGS server-level permission](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-configure-transact-sql#permissions).

```sql
EXECUTE sp_configure 'allow server scoped db credentials', 1;
RECONFIGURE WITH OVERRIDE;
```

---

### Credential name rules

The created DATABASE SCOPED CREDENTIAL must adhere to specific rules in order to be used with `sp_invoke_external_rest_endpoint`. The rules are as follows:

- Must be a valid URL
- The URL domain must be one of those domains included in the allowlist
- The URL must not contain a query string
- Protocol + Fully Qualified Domain Name (FQDN) of the called URL must match Protocol + FQDN of the credential name
- Each part of the called URL path must match completely with the respective part of URL path in the credential name
- The credential must point to a path that is more generic than the request URL. For example, a credential created for path `https://northwind.azurewebsite.net/customers` can't be used for the URL `https://northwind.azurewebsite.net`

#### Collation and credential name rules

[RFC 3986 Section 6.2.2.1](https://www.rfc-editor.org/rfc/rfc3986#section-6.2.2.1) states that "When a URI uses components of the generic syntax, the component syntax equivalence rules always apply; namely, that the scheme and host are case-insensitive," and [RFC 7230 Section 2.7.3](https://www.rfc-editor.org/rfc/rfc7230#section-2.7.3) mentions that "all other are compared in a case-sensitive manner."

As there's a collation rule set at the database level, the following logic is applied, to be coherent with the database collation rule and the RFC mentioned above. (The described rule could potentially be more restrictive than the RFC rules, for example if database is set to use a case-sensitive collation.):

1. Check if the URL and credential match using the RFC, which means:
   - Check the scheme and host using a case-insensitive collation (`Latin1_General_100_CI_AS_KS_WS_SC`)
   - Check all other segments of the URL are compared in a case-sensitive collation (`Latin1_General_100_BIN2`)
1. Check that the URL and credential match using the database collation rules (and without doing any URL encoding).

### Grant permissions to use credential

Database users who access a DATABASE SCOPED CREDENTIAL must have permission to use that credential.

To use the credential, a database user must have `REFERENCES` permission on a specific credential:

```sql
GRANT REFERENCES ON DATABASE SCOPED CREDENTIAL::[<CREDENTIAL_NAME>] TO [<PRINCIPAL>];
```
