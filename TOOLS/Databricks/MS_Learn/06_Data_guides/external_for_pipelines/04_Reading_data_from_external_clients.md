---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_for_pipelines/04_Reading_data_from_external_clients"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable external data access to streaming tables and materialized views - Reading data from external clients

[← How to enable access for a dataset](<03_How_to_enable_access_for_a_dataset.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Enable external data access to streaming tables and materialized views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to configure pipeline-managed and standalone materialized views and streaming tables for access from external systems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines](https://learn.microsoft.com/en-us/azure/databricks/external-access/external-for-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections provide examples of how to read your dataset from different clients and environments.

For setup details, see [Delta client access](<../unity_rest/_index.md>) and [Iceberg client access](<../iceberg/_index.md>).

### Use Unity REST API with the Spark Delta Reader

Use Apache Spark™ version 4.0 or later. You can download from <https://spark.apache.org/downloads.html>.

1. Based on your cloud provider, run the following command to start a Spark SQL shell with Delta 4.0 and Unity Catalog.

   #### AWS

   ```shell
   bin/spark-sql \
       --packages org.apache.spark:spark-hadoop-cloud_2.13:4.0.0,io.unitycatalog:unitycatalog-spark_2.13:0.3.1 \
       --conf spark.sql.extensions=io.delta.sql.DeltaSparkSessionExtension \
       --conf spark.sql.catalog.spark_catalog=io.unitycatalog.spark.UCSingleCatalog \
       --conf spark.hadoop.fs.s3.impl=org.apache.hadoop.fs.s3a.S3AFileSystem \
       --conf spark.sql.catalog.<uc-catalog-name>=io.unitycatalog.spark.UCSingleCatalog \
       --conf spark.sql.catalog.<uc-catalog-name>.uri=<workspace_url> \
       --conf spark.sql.catalog.<uc-catalog-name>.token=<PAT> \
       --conf spark.sql.defaultCatalog=<uc-catalog-name>
   ```

   #### Azure

   ```shell
   bin/spark-sql \
       --packages org.apache.hadoop:hadoop-azure:3.3.6,io.unitycatalog:unitycatalog-spark_2.13:0.3.1 \
       --conf spark.sql.extensions=io.delta.sql.DeltaSparkSessionExtension \
       --conf spark.sql.catalog.spark_catalog=io.unitycatalog.spark.UCSingleCatalog \
       --conf spark.sql.catalog.<uc-catalog-name>=io.unitycatalog.spark.UCSingleCatalog \
       --conf spark.sql.catalog.<uc-catalog-name>.uri=<workspace_url> \
       --conf spark.sql.catalog.<uc-catalog-name>.token=<PAT> \
       --conf spark.sql.defaultCatalog=<uc-catalog-name>
   ```

   #### GCP

   ```shell
   bin/spark-sql \
       --packages io.unitycatalog:unitycatalog-spark_2.13:0.3.1  \
       --conf spark.sql.extensions=io.delta.sql.DeltaSparkSessionExtension \
       --conf spark.sql.catalog.spark_catalog=io.unitycatalog.spark.UCSingleCatalog \
       --conf spark.hadoop.fs.gs.impl=com.google.cloud.hadoop.fs.gcs.GoogleHadoopFileSystem \
       --conf spark.hadoop.fs.AbstractFileSystem.gs.impl=com.google.cloud.hadoop.fs.gcs.GoogleHadoopFS \
       --conf spark.sql.catalog.<uc-catalog-name>=io.unitycatalog.spark.UCSingleCatalog \
       --conf spark.sql.catalog.<uc-catalog-name>.uri=<workspace_url> \
       --conf spark.sql.catalog.<uc-catalog-name>.token=<PAT> \
       --conf spark.sql.defaultCatalog=<uc-catalog-name>
   ```
2. From the SQL shell, you can now access your dataset with Spark SQL. For example:

   ```shell
   spark-sql ()> SELECT * FROM <uc-catalog>.<uc-schema>.<uc-table-name>;
   ```

### Use the Snowflake Iceberg Reader

Within Snowflake, you can use the Iceberg Reader. This requires Iceberg v3 support in Snowflake.

1. Set up the Iceberg REST catalog in Snowflake.

   ```SQL
   CREATE OR REPLACE CATALOG INTEGRATION my_uc_int
     CATALOG_SOURCE = ICEBERG_REST
     TABLE_FORMAT = ICEBERG
     CATALOG_NAMESPACE = '<uc-schema-name>'
     REST_CONFIG = (
       CATALOG_URI = '<workspace-url>/api/2.1/unity-catalog/iceberg-rest'
       CATALOG_NAME = '<uc-catalog-name>'
       ACCESS_DELEGATION_MODE = VENDED_CREDENTIALS
     )
     REST_AUTHENTICATION = (
       TYPE = BEARER
       BEARER_TOKEN = '<PAT>'
     )
     ENABLED = TRUE;

   CREATE OR REPLACE ICEBERG TABLE my_table
     CATALOG = 'my_uc_int'
     CATALOG_TABLE_NAME = '<uc-table-name>';
   ```
2. Access your dataset from Snowflake SQL.

   ```SQL
   ALTER ICEBERG TABLE my_table REFRESH;
   SELECT * FROM my_table;
   ```

### Use the Iceberg REST catalog with Spark Iceberg reader

Use Apache Spark™ version 4.0 or later. You can download from <https://spark.apache.org/downloads.html>.

1. In AWS, run the following command to start a Spark SQL shell with Iceberg v3.

   ```shell
   bin/spark-sql \
     --packages org.apache.iceberg:iceberg-spark-runtime-4.0_2.13:1.10.0,org.apache.iceberg:iceberg-aws-bundle:1.10.0 \
     --conf spark.sql.extensions=org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions \
     --conf spark.sql.catalog.<uc-catalog-name>=org.apache.iceberg.spark.SparkCatalog \
     --conf spark.sql.catalog.<uc-catalog-name>.io-impl=org.apache.iceberg.aws.s3.S3FileIO \
     --conf spark.sql.catalog.<uc-catalog-name>.type=rest \
     --conf spark.sql.catalog.<uc-catalog-name>.uri=<workspace_url>/api/2.1/unity-catalog/iceberg-rest \
     --conf spark.sql.catalog.<uc-catalog-name>.token='<PAT>' \
     --conf spark.sql.catalog.<uc-catalog-name>.warehouse=<uc-catalog-name> \
     --conf spark.sql.iceberg.vectorization.enabled=false
   ```
2. Access your dataset from Spark SQL.

   ```shell
   spark-sql ()> SELECT * FROM <uc-catalog>.<uc-schema>.<uc-table-name>;
   ```

## Migrate from compatibility mode

If you are currently sharing a dataset using [compatibility mode](<../compatibility_mode/_index.md>), you can migrate to using external data access.

1. Enable this feature following the steps in [How to enable access for a dataset](#enable).
2. Disable compatibility mode. See [Disable Compatibility Mode](<../compatibility_mode/_index.md>)
