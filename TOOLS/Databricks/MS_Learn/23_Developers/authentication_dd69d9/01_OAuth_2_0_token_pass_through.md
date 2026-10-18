---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_dd69d9/01_OAuth_2_0_token_pass_through"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks JDBC Driver - OAuth 2.0 token pass-through

[← overview](<_index.md>) · [OAuth user-to-machine (U2M) authentication →](<02_OAuth_user_to_machine_U2M_authenti.md>) · section 1/4 of [Authentication settings for the Databricks JDBC Driver](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to configure authentication settings such as OAuth and PAT for the Databricks JDBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The JDBC driver accepts OAuth tokens in the `Auth_AccessToken` property. You can pass either a Azure Databricks OAuth token directly, or a JSON Web Token (JWT) from an external identity provider. If you pass an external IdP token, Azure Databricks automatically exchanges it for a Azure Databricks token using [token federation](<../oauth_federation.md>).

In the following examples, replace the following placeholders:

- `<oauth-token>` with a Azure Databricks OAuth 2.0 token or an external IdP JWT.
- To get the values for `<server-hostname>` and `<http-path>`, see [Configure a connection to Databricks using the Databricks JDBC Driver](<../configure_35cde8.md>).

The required properties are:

- `AuthMech` set to `11` (OAuth 2.0 authentication)
- `Auth_Flow` set to `0` (token pass-through mode)
- `Auth_AccessToken` set to a Azure Databricks OAuth token or an external IdP JWT

See [Authentication properties](<../properties/_index.md>).

For a JDBC connection URL:

```
jdbc:databricks://<server-hostname>:443;httpPath=<http-path>;AuthMech=11;Auth_Flow=0;Auth_AccessToken=<oauth-token>
```

In Java code:

```java
// ...
String url = "jdbc:databricks://<server-hostname>:443";
Properties p = new java.util.Properties();
p.put("httpPath", "<http-path>");
p.put("AuthMech", "11");
p.put("Auth_Flow", "0");
p.put("Auth_AccessToken", "<oauth-token>");
// ...
Connection conn = DriverManager.getConnection(url, p);
// ...
```

### Token federation with an external identity provider

If you authenticate with a token from an external identity provider such as Okta, Microsoft Entra ID, Keycloak, or any OIDC-compliant IdP, Azure Databricks performs the token exchange automatically. The JDBC configuration is the same as token pass-through. Pass the IdP token in `Auth_AccessToken` and the driver handles the rest.

Before using token federation, you must:

1. Create a federation policy in your Azure Databricks account that trusts the external IdP. A federation policy specifies the issuer URL, expected audience values, and the JWT claim used to map to an Azure Databricks user. See [Authenticate access to Azure Databricks using OAuth token federation](<../oauth_federation.md>).
2. Verify that a matching Azure Databricks user exists. The user's email or other identifier must match the `subject_claim` value in the JWT.
3. Verify that the IdP's OIDC discovery endpoint is publicly reachable so Azure Databricks can fetch signing keys to verify the token.
