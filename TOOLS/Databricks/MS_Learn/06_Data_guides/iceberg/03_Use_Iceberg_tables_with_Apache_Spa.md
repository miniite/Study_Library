---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/iceberg/03_Use_Iceberg_tables_with_Apache_Spa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access Azure Databricks tables from Apache Iceberg clients - Use Iceberg tables with Apache Spark

[← Requirements](<02_Requirements.md>) · [Access Azure Databricks tables with Snowflake →](<04_Access_Azure_Databricks_tables_wit.md>) · section 3/6 of [Access Azure Databricks tables from Apache Iceberg clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to configure access to Azure Databricks tables from Apache Iceberg clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg](https://learn.microsoft.com/en-us/azure/databricks/external-access/iceberg); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following examples show how to configure Apache Spark to access Azure Databricks tables through the Iceberg REST Catalog API. Azure Databricks supports OAuth and personal access token (PAT) authentication.

To access tables across multiple catalogs, you must configure each catalog separately.

Note

You must include the Iceberg Spark runtime JAR and the cloud-specific bundle JAR in your Spark packages. The runtime JAR version must match your Spark and Scala versions. For example, for Spark 3.5 with Scala 2.12:

- `org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:<iceberg-version>`

Plus the cloud-specific bundle:

- AWS: `org.apache.iceberg:iceberg-aws-bundle:<iceberg-version>`
- Azure: `org.apache.iceberg:iceberg-azure-bundle:<iceberg-version>`
- GCP: `org.apache.iceberg:iceberg-gcp-bundle:<iceberg-version>`

For details, see [the documentation for the Iceberg AWS integration for Spark](https://iceberg.apache.org/docs/latest/aws/#spark). These JARs are not required when accessing Iceberg tables from Azure Databricks clusters.

### OAuth authentication

#### CLI

```bash
pyspark \
  --packages org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:<iceberg-version>,org.apache.iceberg:iceberg-aws-bundle:<iceberg-version> \
  --conf "spark.sql.catalog.<spark-catalog-name>=org.apache.iceberg.spark.SparkCatalog" \
  --conf "spark.sql.catalog.<spark-catalog-name>.type=rest" \
  --conf "spark.sql.catalog.<spark-catalog-name>.rest.auth.type=oauth2" \
  --conf "spark.sql.catalog.<spark-catalog-name>.uri=https://<workspace-url>/api/2.1/unity-catalog/iceberg-rest" \
  --conf "spark.sql.catalog.<spark-catalog-name>.oauth2-server-uri=https://<workspace-url>/oidc/v1/token" \
  --conf "spark.sql.catalog.<spark-catalog-name>.credential=<oauth_client_id>:<oauth_client_secret>" \
  --conf "spark.sql.catalog.<spark-catalog-name>.warehouse=<uc-catalog-name>" \
  --conf "spark.sql.catalog.<spark-catalog-name>.scope=all-apis"
```

#### Python

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .config("spark.jars.packages", "org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:<iceberg-version>,org.apache.iceberg:iceberg-aws-bundle:<iceberg-version>") \
    .config("spark.sql.catalog.<spark-catalog-name>", "org.apache.iceberg.spark.SparkCatalog") \
    .config("spark.sql.catalog.<spark-catalog-name>.type", "rest") \
    .config("spark.sql.catalog.<spark-catalog-name>.rest.auth.type", "oauth2") \
    .config("spark.sql.catalog.<spark-catalog-name>.uri", "https://<workspace-url>/api/2.1/unity-catalog/iceberg-rest") \
    .config("spark.sql.catalog.<spark-catalog-name>.oauth2-server-uri", "https://<workspace-url>/oidc/v1/token") \
    .config("spark.sql.catalog.<spark-catalog-name>.credential", "<oauth_client_id>:<oauth_client_secret>") \
    .config("spark.sql.catalog.<spark-catalog-name>.warehouse", "<uc-catalog-name>") \
    .config("spark.sql.catalog.<spark-catalog-name>.scope", "all-apis") \
    .getOrCreate()
```

Replace the following variables:

- `<spark-catalog-name>`: The name you want to assign the catalog in your Spark session.
- `<uc-catalog-name>`: The name of the catalog in Unity Catalog that contains your tables.
- `<oauth_client_id>`: OAuth client ID for the authenticating principal.
- `<oauth_client_secret>`: OAuth client secret for the authenticating principal.
- `<iceberg-version>`: The Iceberg version to use, for example `1.9.2`.

- `<workspace-url>`: The Azure Databricks [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>). For example, `adb-1234567890123456.12.azuredatabricks.net`.

### PAT authentication

#### CLI

```bash
pyspark \
  --packages org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:<iceberg-version>,org.apache.iceberg:iceberg-aws-bundle:<iceberg-version> \
  --conf "spark.sql.catalog.<spark-catalog-name>=org.apache.iceberg.spark.SparkCatalog" \
  --conf "spark.sql.catalog.<spark-catalog-name>.type=rest" \
  --conf "spark.sql.catalog.<spark-catalog-name>.uri=https://<workspace-url>/api/2.1/unity-catalog/iceberg-rest" \
  --conf "spark.sql.catalog.<spark-catalog-name>.token=<token>" \
  --conf "spark.sql.catalog.<spark-catalog-name>.warehouse=<uc-catalog-name>"
```

#### Python

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .config("spark.jars.packages", "org.apache.iceberg:iceberg-spark-runtime-3.5_2.12:<iceberg-version>,org.apache.iceberg:iceberg-aws-bundle:<iceberg-version>") \
    .config("spark.sql.catalog.<spark-catalog-name>", "org.apache.iceberg.spark.SparkCatalog") \
    .config("spark.sql.catalog.<spark-catalog-name>.type", "rest") \
    .config("spark.sql.catalog.<spark-catalog-name>.uri", "https://<workspace-url>/api/2.1/unity-catalog/iceberg-rest") \
    .config("spark.sql.catalog.<spark-catalog-name>.token", "<token>") \
    .config("spark.sql.catalog.<spark-catalog-name>.warehouse", "<uc-catalog-name>") \
    .getOrCreate()
```

Replace the following variables:

- `<spark-catalog-name>`: The name you want to assign the catalog in your Spark session.
- `<uc-catalog-name>`: The name of the catalog in Unity Catalog that contains your tables.
- `<token>`: A personal access token (PAT) for the authenticating principal. See [Authenticate with Azure Databricks personal access tokens (legacy)](<../../23_Developers/pat/_index.md>).
- `<iceberg-version>`: The Iceberg version to use, for example `1.9.2`.

- `<workspace-url>`: The Azure Databricks [workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>). For example, `adb-1234567890123456.12.azuredatabricks.net`.
