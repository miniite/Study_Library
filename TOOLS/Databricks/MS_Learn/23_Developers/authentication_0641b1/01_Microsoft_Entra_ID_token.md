---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_0641b1/01_Microsoft_Entra_ID_token"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks JDBC Driver (Simba) - Microsoft Entra ID token

[← overview](<_index.md>) · [OAuth 2.0 tokens →](<02_OAuth_2_0_tokens.md>) · section 1/6 of [Authentication settings for the Databricks JDBC Driver (Simba)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to configure Azure Databricks authentication settings for the Databricks JDBC Driver (Simba).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

ODBC and JDBC drivers 2.6.15 and above support Microsoft Entra ID tokens for an Azure Databricks user or a Microsoft Entra ID service principal.

To create a Microsoft Entra ID access token, do the following:

- For an Azure Databricks user, you can use the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli). See [Get Microsoft Entra ID tokens manually](<../aad_token_manual/_index.md>).
- For a Microsoft Entra ID service principal, see [Get tokens for service principals](<../aad_token_manual/02_Get_tokens_for_service_principals.md#get-tokens-for-service-principals>). To create a Microsoft Entra ID managed service principal, see [Service principals](<../../25_Administration/service_principals.md>).

Microsoft Entra ID access tokens have a default lifetime of about one hour. Refresh an access token programmatically for an existing session without breaking the connection by running the code in [Refresh tokens](<../aad_token_manual/04_Refresh_tokens.md#refresh-tokens>). For instructions, see [Using OAuth 2.0](https://documentation.insightsoftware.com/simba-databricks-jdbc-driver-installation-and-configuration-guide/Content/JDBC/sp/Authenication/oauth_2.0.htm) in the Databricks JDBC Driver Guide.

To authenticate using a Microsoft Entra ID token, set the following configuration.

For a JDBC connection URL with embedded general configuration properties and sensitive credential properties:

```
jdbc:databricks://<server-hostname>:443;httpPath=<http-path>;AuthMech=11;Auth_Flow=0;Auth_AccessToken=<microsoft-entra-id-token>
```

For Java code with general configuration properties and sensitive credential properties set outside of the JDBC connection URL:

```java
// ...
String url = "jdbc:databricks://<server-hostname>:443";
Properties p = new java.util.Properties();
p.put("httpPath", "<http-path>");
p.put("AuthMech", "11");
p.put("Auth_Flow", "0");
p.put("Auth_AccessToken", "<microsoft-entra-id-token>");
// ...
Connection conn = DriverManager.getConnection(url, p);
// ...
```

- In the preceding URL or Java code, replace `<microsoft-entra-id-token>` with the Microsoft Entra ID token.
- To get the values for `<server-hostname>` and `<http-path>`, see [Compute settings for the Databricks JDBC Driver (Simba)](<../compute_1b02e7.md>).

For more information, see the **Token Pass-through** section in the Databricks JDBC Driver Guide ([HTML](https://documentation.insightsoftware.com/simba-databricks-jdbc-driver-installation-and-configuration-guide/Content/JDBC/sp/Authenication/oauth_2.0.htm) or [PDF](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/databricks-jdbc-driver-install-and-configuration-guide.pdf)).
