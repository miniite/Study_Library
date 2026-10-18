---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_0641b1/02_OAuth_2_0_tokens"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks JDBC Driver (Simba) - OAuth 2.0 tokens

[← Microsoft Entra ID token](<01_Microsoft_Entra_ID_token.md>) · [OAuth user-to-machine (U2M) authentication →](<03_OAuth_user_to_machine_U2M_authenti.md>) · section 2/6 of [Authentication settings for the Databricks JDBC Driver (Simba)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to configure Azure Databricks authentication settings for the Databricks JDBC Driver (Simba).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

JDBC driver 2.6.36 and above supports an OAuth 2.0 token for a Microsoft Entra ID service principal. This is also known as OAuth 2.0 *token pass-through* authentication.

- To create an OAuth 2.0 token for token pass-through authentication for a Microsoft Entra ID service principal, see [Manually generate OAuth M2M access tokens](<../oauth_m2m/_index.md>). Make a note of the service principal's OAuth `access_token` value.
- To create a Microsoft Entra ID managed service principal, see [Service principals](<../../25_Administration/service_principals.md>).

Important

JDBC driver 2.6.36 and above supports using Azure Databricks OAuth secrets to create OAuth 2.0 tokens. Microsoft Entra ID secrets are not supported.

OAuth 2.0 tokens have a default lifetime of 1 hour. To generate a new OAuth 2.0 token, repeat this process.

To authenticate using OAuth 2.0 token pass-through authentication, set the following configuration.

For a JDBC connection URL with embedded general configuration properties and sensitive credential properties:

```
jdbc:databricks://<server-hostname>:443;httpPath=<http-path>;AuthMech=11;Auth_Flow=0;Auth_AccessToken=<oauth-token>
```

For Java code with general configuration properties and sensitive credential properties set outside of the JDBC connection URL:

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

- In the preceding URL or Java code, replace `<oauth-token>` with the Azure Databricks OAuth token. (Microsoft Entra ID tokens are not supported for OAuth 2.0 token pass-through authentication.)
- To get the values for `<server-hostname>` and `<http-path>`, see [Compute settings for the Databricks JDBC Driver (Simba)](<../compute_1b02e7.md>).

For more information, see the **Token Pass-through** section in the Databricks JDBC Driver Guide ([HTML](https://documentation.insightsoftware.com/simba-databricks-jdbc-driver-installation-and-configuration-guide/Content/JDBC/sp/Authenication/oauth_2.0.htm) or [PDF](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/databricks-jdbc-driver-install-and-configuration-guide.pdf)).
