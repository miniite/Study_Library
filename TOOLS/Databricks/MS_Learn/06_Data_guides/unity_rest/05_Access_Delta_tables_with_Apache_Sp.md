---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/unity_rest/05_Access_Delta_tables_with_Apache_Sp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access Databricks tables from Delta clients - Access Delta tables with Apache Spark using OAuth authentication

[← Access Delta tables with Apache Spark using PAT authentication](<04_Access_Delta_tables_with_Apache_Sp.md>) · [overview ↑](<_index.md>) · section 5/5 of [Access Databricks tables from Delta clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to create, read, and write to Databricks tables from external Delta clients using the Unity REST API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest](https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks also supports OAuth machine-to-machine (M2M) authentication. OAuth automatically handles token and credential renewal for Unity Catalog authentication.

OAuth authentication for external Spark clients requires:

- Unity Catalog Spark client version 0.5.0 or later (`io.unitycatalog:unitycatalog-spark`)
- Apache Spark 4.0 or 4.1
- Delta Spark 4.3.0 or later
- An OAuth M2M service principal with appropriate permissions. See [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>).

The following configuration is required to create, read, or write to Unity Catalog managed tables and external Delta tables with Apache Spark using OAuth authentication:

```
"spark.sql.extensions": "io.delta.sql.DeltaSparkSessionExtension",
"spark.sql.catalog.spark_catalog": "org.apache.spark.sql.delta.catalog.DeltaCatalog",
"spark.sql.catalog.<uc-catalog-name>": "io.unitycatalog.spark.UCSingleCatalog",
"spark.sql.catalog.<uc-catalog-name>.uri": "<workspace-url>",
"spark.sql.catalog.<uc-catalog-name>.auth.type": "oauth",
"spark.sql.catalog.<uc-catalog-name>.auth.oauth.uri": "<oauth-token-endpoint>",
"spark.sql.catalog.<uc-catalog-name>.auth.oauth.clientId": "<oauth-client-id>",
"spark.sql.catalog.<uc-catalog-name>.auth.oauth.clientSecret": "<oauth-client-secret>",
"spark.sql.defaultCatalog": "<uc-catalog-name>",
"spark.jars.packages": "io.delta:delta-spark_4.1_2.13:4.3.0,io.unitycatalog:unitycatalog-spark_4.1_2.13:0.5.0,org.apache.hadoop:hadoop-azure:3.4.2"
```

Substitute the following variables:

- `<uc-catalog-name>`: The name of the catalog in Unity Catalog that contains your tables.
- `<oauth-token-endpoint>`: OAuth token endpoint URL. To construct this URL:
  1. Locate your Azure Databricks [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>).
  2. Use the format: `https://<workspace-url>/oidc/v1/token`
- `<oauth-client-id>`: OAuth client ID for your service principal. See [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>).
- `<oauth-client-secret>`: OAuth client secret for your service principal. See [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>).

- `<workspace-url>`: The Azure Databricks [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>), including the workspace ID. For example, `adb-1234567890123456.12.azuredatabricks.net`.

Note

The package versions shown above are current as of the last update to this page. Newer versions might be available. Verify that package versions are compatible with your Spark version.
