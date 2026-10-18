---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_0641b1/04_Microsoft_Entra_ID_OAuth_user_to_m"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks JDBC Driver (Simba) - Microsoft Entra ID OAuth user-to-machine (U2M) authentication

[← OAuth user-to-machine (U2M) authentication](<03_OAuth_user_to_machine_U2M_authenti.md>) · [OAuth machine-to-machine (M2M) authentication →](<05_OAuth_machine_to_machine_M2M_authe.md>) · section 4/6 of [Authentication settings for the Databricks JDBC Driver (Simba)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to configure Azure Databricks authentication settings for the Databricks JDBC Driver (Simba).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

JDBC driver 2.7.1 and above supports Microsoft Entra ID OAuth user-to-machine (U2M) authentication for an Azure Databricks user. This is also known as OAuth 2.0 *browser-based* authentication.

OAuth U2M or OAuth 2.0 browser-based authentication has no prerequisites. OAuth 2.0 tokens have a default lifetime of 1 hour. OAuth U2M or OAuth 2.0 browser-based authentication should refresh expired OAuth 2.0 tokens for you automatically.

Note

OAuth U2M or OAuth 2.0 browser-based authentication works only with applications that run locally. It does not work with server-based or cloud-based applications.

To authenticate using Microsoft Entra ID OAuth user-to-machine (U2M), the OAuth client (application) must be registered in Microsoft Entra ID, see [Register a client application in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app). Then set the following configuration:

For a JDBC connection URL with embedded general configuration properties and sensitive credential properties:

```
jdbc:databricks://<server-hostname>:443;httpPath=<http-path>;AuthMech=11;Auth_Flow=2;TokenCachePassPhrase=<passphrase>;EnableTokenCache=0;OIDCDiscoveryEndpoint=<endpoint>;EnableOIDCDiscovery=true
```

For Java code with general configuration properties and sensitive credential properties set outside of the JDBC connection URL:

```java
// ...
String url = "jdbc:databricks://<server-hostname>:443";
Properties p = new java.util.Properties();
p.put("httpPath", "<http-path>");
p.put("AuthMech", "11");
p.put("Auth_Flow", "2")
p.put("TokenCachePassPhrase", "<passphrase>");
p.put("EnableTokenCache", "0");
p.put("OIDCDiscoveryEndpoint", "https://login.microsoftonline.com/<azureTenantId>/v2.0/.well-known/openid-configuration");
p.put("EnableOIDCDiscovery", "true");
// ...
Connection conn = DriverManager.getConnection(url, p);
// ...
```

- In the preceding URL or Java code, replace `<passphrase>` with a passphrase of your choice. The driver uses this key for refresh token encryption.
- To get the values for `<server-hostname>` and `<http-path>`, see [Compute settings for the Databricks JDBC Driver (Simba)](<../compute_1b02e7.md>).

For more information, see the **Using Browser Based Authentication** section in the Databricks JDBC Driver Guide ([HTML](https://documentation.insightsoftware.com/simba-databricks-jdbc-driver-installation-and-configuration-guide/Content/JDBC/sp/Authenication/oauth_2.0.htm) or [PDF](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/databricks-jdbc-driver-install-and-configuration-guide.pdf)).
