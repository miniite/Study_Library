---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/unity_rest/04_Access_Delta_tables_with_Apache_Sp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access Databricks tables from Delta clients - Access Delta tables with Apache Spark using PAT authentication

[← Limitations](<03_Limitations.md>) · [Access Delta tables with Apache Spark using OAuth authentication →](<05_Access_Delta_tables_with_Apache_Sp.md>) · section 4/5 of [Access Databricks tables from Delta clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to create, read, and write to Databricks tables from external Delta clients using the Unity REST API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest](https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

PAT authentication for external Spark clients requires:

- Unity Catalog Spark client version 0.5.0 or above (`io.unitycatalog:unitycatalog-spark`)
- Apache Spark 4.0 or 4.1
- Delta Spark 4.3.0 or above
- A personal access token for the principal accessing Unity Catalog. See [Authorize access to Azure Databricks resources](<../../23_Developers/auth.md>).

The following configuration is required to read or write to Unity Catalog managed and external Delta tables with Apache Spark using PAT authentication:

```
"spark.sql.extensions": "io.delta.sql.DeltaSparkSessionExtension",
"spark.sql.catalog.spark_catalog": "org.apache.spark.sql.delta.catalog.DeltaCatalog",
"spark.sql.catalog.<uc-catalog-name>": "io.unitycatalog.spark.UCSingleCatalog",
"spark.sql.catalog.<uc-catalog-name>.uri": "<workspace-url>",
"spark.sql.catalog.<uc-catalog-name>.token": "<token>",
"spark.sql.defaultCatalog": "<uc-catalog-name>",
"spark.jars.packages": "io.delta:delta-spark_4.1_2.13:4.3.0,io.unitycatalog:unitycatalog-spark_4.1_2.13:0.5.0,org.apache.hadoop:hadoop-azure:3.4.2"
```

Substitute the following variables:

- `<uc-catalog-name>`: The name of the catalog in Unity Catalog that contains your tables.
- `<token>`: Personal access token (PAT) for the principal configuring the integration.

- `<workspace-url>`: The Azure Databricks [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>), including the workspace ID. For example, `adb-1234567890123456.12.azuredatabricks.net`.

Note

The package versions shown above are current as of the last update to this page. Newer versions might be available. Verify that package versions are compatible with your Spark version.

For additional details about configuring Apache Spark for cloud object storage, see the [Unity Catalog OSS documentation](https://docs.unitycatalog.io/integrations/unity-catalog-spark/#optional-running-spark-sql-for-cloud-object-stores).

Important

Databricks Runtime 16.4 and above is required to read from, write to, or create tables with catalog commits enabled.
Databricks Runtime 18.0 and above is required to enable or disable catalog commits on existing tables.

To create managed Delta tables with [catalog commits](<../../21_Tables/catalog_commits.md>), use the following SQL:

```sql
CREATE TABLE <uc-catalog-name>.<schema-name>.<table-name> (id INT, desc STRING)
USING delta
TBLPROPERTIES ('delta.feature.catalogManaged' = 'supported');
```

To create external Delta tables, use the following SQL:

```sql
CREATE TABLE <uc-catalog-name>.<schema-name>.<table-name> (id INT, desc STRING)
USING delta
LOCATION <path>;
```
