---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_dd69d9/02_OAuth_user_to_machine_U2M_authenti"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks JDBC Driver - OAuth user-to-machine (U2M) authentication

[← OAuth 2.0 token pass-through](<01_OAuth_2_0_token_pass_through.md>) · [OAuth machine-to-machine (M2M) authentication →](<03_OAuth_machine_to_machine_M2M_authe.md>) · section 2/4 of [Authentication settings for the Databricks JDBC Driver](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to configure authentication settings such as OAuth and PAT for the Databricks JDBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

OAuth U2M authentication lets you sign in to Azure Databricks through a browser. The driver opens a browser window, you authenticate, and the driver receives an OAuth token. The driver uses the built-in OAuth client ID `databricks-sql-jdbc`.

This authentication type has no prerequisites. Tokens have a default lifetime of one hour and refresh automatically when they expire.

Note

OAuth U2M works only with locally run applications. It doesn't work with server-based or cloud-based applications.

In the following examples, replace the following placeholders:

- `<passphrase>` with a passphrase of your choice. The driver uses this key for refresh token encryption.
- To get the values for `<server-hostname>` and `<http-path>`, see [Configure a connection to Databricks using the Databricks JDBC Driver](<../configure_35cde8.md>).

The required properties are:

- `AuthMech` set to `11` (OAuth 2.0 authentication)
- `Auth_Flow` set to `2` (U2M browser-based mode)
- `TokenCachePassPhrase` set to the passphrase used to encrypt your cached OAuth U2M credentials. This prevents repeated browser-based authentications. To opt out of token caching, set `EnableTokenCache` to `0`.

See [Authentication properties](<../properties/_index.md>).

In a JDBC connection URL:

```
jdbc:databricks://<server-hostname>:443;httpPath=<http-path>;AuthMech=11;Auth_Flow=2;TokenCachePassPhrase=<passphrase>;EnableTokenCache=0
```

In Java code:

```java
// ...
String url = "jdbc:databricks://<server-hostname>:443";
Properties p = new java.util.Properties();
p.put("httpPath", "<http-path>");
p.put("AuthMech", "11");
p.put("Auth_Flow", "2");
p.put("TokenCachePassPhrase", "<passphrase>");
p.put("EnableTokenCache", "0");
// ...
Connection conn = DriverManager.getConnection(url, p);
// ...
```
