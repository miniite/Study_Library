---
id: "TOOLS/Databricks/MS_Learn/23_Developers/authentication_dd69d9/04_Databricks_personal_access_token"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication settings for the Databricks JDBC Driver - Databricks personal access token

[← OAuth machine-to-machine (M2M) authentication](<03_OAuth_machine_to_machine_M2M_authe.md>) · [overview ↑](<_index.md>) · section 4/4 of [Authentication settings for the Databricks JDBC Driver](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to configure authentication settings such as OAuth and PAT for the Databricks JDBC Driver.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication](https://learn.microsoft.com/en-us/azure/databricks/integrations/jdbc-oss/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Personal access tokens are best for testing scenarios. Azure Databricks recommends more secure authentication types for production scenarios.

To create a Databricks personal access token, follow the steps in [Create personal access tokens for workspace users](<../pat/_index.md>).

In the following examples, replace the following placeholders:

- `<personal-access-token>` with the Databricks personal access token for your workspace user.
- To get the values for `<server-hostname>` and `<http-path>`, see [Configure a connection to Databricks using the Databricks JDBC Driver](<../configure_35cde8.md>).

The required properties are:

- `AuthMech` set to `3` (token authentication)
- `UID` set to the literal string `token`
- `PWD` or `password` set to your Databricks personal access token value

See [Authentication properties](<../properties/_index.md>).

In a JDBC connection URL:

```
jdbc:databricks://<server-hostname>:443;httpPath=<http-path>;AuthMech=3;UID=token;PWD=<personal-access-token>
```

In Java code:

```java
// ...
String url = "jdbc:databricks://<server-hostname>:443";
Properties p = new java.util.Properties();
p.put("httpPath", "<http-path>");
p.put("AuthMech", "3");
p.put("UID", "token");
p.put("PWD", "<personal-access-token>");
// ...
Connection conn = DriverManager.getConnection(url, p);
// ...
```
