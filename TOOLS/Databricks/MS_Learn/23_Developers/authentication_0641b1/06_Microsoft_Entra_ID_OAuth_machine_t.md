---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_0641b1/06_Microsoft_Entra_ID_OAuth_machine_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks JDBC Driver (Simba) - Microsoft Entra ID OAuth machine-to-machine (M2M) authentication

[← OAuth machine-to-machine (M2M) authentication](<05_OAuth_machine_to_machine_M2M_authe.md>) · [overview ↑](<_index.md>) · section 6/6 of [Authentication settings for the Databricks JDBC Driver (Simba)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to configure Azure Databricks authentication settings for the Databricks JDBC Driver (Simba).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

JDBC driver 2.7.1 and above supports Microsoft Entra ID OAuth machine-to-machine (M2M) authentication for a Microsoft Entra ID service principal. This is also known as OAuth 2.0 *client credentials* authentication.

To configure Entra ID OAuth M2M authentication, do the following:

1. Create a Microsoft Entra ID managed service principal and then assign it to Azure Databricks accounts and workspaces. To do this, see [Service principals](<../../25_Administration/service_principals.md>).
2. Create an Entra ID OAuth secret for the service principal. To do this, see [Manually generate OAuth M2M access tokens](<../oauth_m2m/_index.md>).
3. Give the service principal access to your cluster or warehouse. See [Compute permissions](<../../18_Compute/clusters_manage/_index.md>) or [Manage a SQL warehouse](<../../18_Compute/create/_index.md>).

To authenticate using Entra ID OAuth machine-to-machine (M2M), set the following configuration.

For a JDBC connection URL with embedded general configuration properties and sensitive credential properties:

```
jdbc:databricks://<server-hostname>:443;httpPath=<http-path>;AuthMech=11;Auth_Flow=1;OAuth2ClientId=<service-principal-application-id>;OAuth2Secret=<service-principal-oauth-secret>;OIDCDiscoveryEndpoint=<endpoint>;EnableOIDCDiscovery=true
```

For Java code with general configuration properties and sensitive credential properties set outside of the JDBC connection URL:

```java
// ...
String url = "jdbc:databricks://<server-hostname>:443";
Properties p = new java.util.Properties();
p.put("httpPath", "<http-path>");
p.put("AuthMech", "11");
p.put("Auth_Flow", "1");
p.put("OAuth2ClientId", "<entra-id-service-principal-application-id>");
p.put("OAuth2Secret", "<entra-id-service-principal-client-secret>");
p.put("OIDCDiscoveryEndpoint", "https://login.microsoftonline.com/<AzureTenantId>/v2.0/.well-known/openid-configuration");
p.put("EnableOIDCDiscovery", "true");
// ...
Connection conn = DriverManager.getConnection(url, p);
// ...
```

- In the preceding URL or Java code, replace the following placeholders:
  - Replace `<entra-id-service-principal-application-id>` with the service principal's application ID value in Entra.
  - Replace `<entra-id-service-principal-client-secret>` with the service principal's secret in Entra. This is the client secret you create in Certificates & secrets in Microsoft Entra ID.
  - To get the values for `<server-hostname>` and `<http-path>`, see [Compute settings for the Databricks JDBC Driver (Simba)](<../compute_1b02e7.md>).
