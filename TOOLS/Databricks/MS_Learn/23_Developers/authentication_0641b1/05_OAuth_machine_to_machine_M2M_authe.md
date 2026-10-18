---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_0641b1/05_OAuth_machine_to_machine_M2M_authe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks JDBC Driver (Simba) - OAuth machine-to-machine (M2M) authentication

[← Microsoft Entra ID OAuth user-to-machine (U2M) authentication](<04_Microsoft_Entra_ID_OAuth_user_to_m.md>) · [Microsoft Entra ID OAuth machine-to-machine (M2M) authentication →](<06_Microsoft_Entra_ID_OAuth_machine_t.md>) · section 5/6 of [Authentication settings for the Databricks JDBC Driver (Simba)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to configure Azure Databricks authentication settings for the Databricks JDBC Driver (Simba).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

JDBC driver 2.6.36 and above supports OAuth machine-to-machine (M2M) authentication for a Microsoft Entra ID service principal. This is also known as OAuth 2.0 *client credentials* authentication.

Note

JDBC 2.6.40.1071 resolves the issue in older versions that connecting using M2M for private link workspaces was not supported.

To configure OAuth M2M or OAuth 2.0 client credentials authentication, do the following:

1. Create a Microsoft Entra ID managed service principal and then assign it to Azure Databricks accounts and workspaces. To do this, see [Service principals](<../../25_Administration/service_principals.md>).
2. Create an Azure Databricks OAuth secret for the service principal. To do this, see [Manually generate OAuth M2M access tokens](<../oauth_m2m/_index.md>).
3. Give the service principal access to your cluster or warehouse. See [Compute permissions](<../../18_Compute/clusters_manage/_index.md>) or [Manage a SQL warehouse](<../../18_Compute/create/_index.md>).

To authenticate using OAuth machine-to-machine (M2M) or OAuth 2.0 client credentials authentication, set the following configuration.

For a JDBC connection URL with embedded general configuration properties and sensitive credential properties:

```
jdbc:databricks://<server-hostname>:443;httpPath=<http-path>;AuthMech=11;Auth_Flow=1;OAuth2ClientId=<service-principal-application-id>;OAuth2Secret=<service-principal-oauth-secret>
```

For Java code with general configuration properties and sensitive credential properties set outside of the JDBC connection URL:

```java
// ...
String url = "jdbc:databricks://<server-hostname>:443";
Properties p = new java.util.Properties();
p.put("httpPath", "<http-path>");
p.put("AuthMech", "11");
p.put("Auth_Flow", "1");
p.put("OAuth2ClientId", "<service-principal-application-id>");
p.put("OAuth2Secret", "<service-principal-oauth-secret>");
// ...
Connection conn = DriverManager.getConnection(url, p);
// ...
```

- In the preceding URL or Java code, replace the following placeholders:
  - Replace `<service-principal-application-id>` with the service principal's **Application (client) ID** value.
  - Replace `<service-principal-oauth-secret>` with the service principal's Azure Databricks OAuth secret. (Microsoft Entra ID secrets are not supported for OAuth M2M or OAuth 2.0 client credentials authentication.)
  - To get the values for `<server-hostname>` and `<http-path>`, see [Compute settings for the Databricks JDBC Driver (Simba)](<../compute_1b02e7.md>).

For more information, see the **Using M2M Based Authentication** section in the Databricks JDBC Driver Guide ([HTML](https://documentation.insightsoftware.com/simba-databricks-jdbc-driver-installation-and-configuration-guide/Content/JDBC/sp/Authenication/oauth_2.0.htm) or [PDF](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/databricks-jdbc-driver-install-and-configuration-guide.pdf)).
