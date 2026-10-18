---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/catalog_federation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/catalog-federation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is catalog federation?

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/catalog-federation)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about catalog federation in Databricks Lakehouse Federation and how to use it to query an external Hive metastore, AWS Glue, a legacy Databricks Hive metastore, Snowflake, or OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/catalog-federation](https://learn.microsoft.com/en-us/azure/databricks/query-federation/catalog-federation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With catalog federation, you directly access the foreign table in object storage. The query is only executed using Databricks compute and is therefore more cost-effective and performance-optimized. Catalog federation is used to federate to platforms that have catalog services and support open table formats like external Hive metastores, legacy Databricks Hive metastores, Salesforce Data 360, Snowflake, OneLake, Palantir Foundry, and Workday Data Connect.

![Catalog federation overview diagram](<../_media/catalog_federation_diagram_4c33bb_bd275f.png>)

## Common use cases

Common use cases include:

- As a step in the migration path to Unity Catalog, enabling incremental migration without code adaptation, with some of your workloads continuing to use data registered in your external catalog while others are migrated.
- To provide a longer-term hybrid model for organizations that must maintain some data in an external catalog alongside their data that is registered in Unity Catalog.

## Overview of catalog federation​

With catalog federation, you create a connection from your Databricks workspace to your external catalog, and Unity Catalog crawls the external catalog to populate a foreign catalog, sometimes called a federated catalog, that enables your organization to work with your external catalog tables in Unity Catalog, providing centralized access controls, lineage, search, and more.

Federated external catalogs that are external to your Databricks workspace allow reads using Unity Catalog. Internal Hive metastores allow reads and writes, updating the Hive metastore metadata as well as the Unity Catalog metadata when you modify metadata.

When you query foreign tables in a federated external catalog, Unity Catalog provides the governance layer, performing functions such as access control checks and auditing, while queries are executed using external catalog semantics. For example, if a user queries a table stored in Parquet format in a foreign catalog:

- Unity Catalog checks if the user has access to the table and infers lineage for the query.
- The query itself runs against the underlying external catalog, leveraging the latest metadata and partition information stored there.

## What are authorized paths?​

When you create a foreign catalog backed by Hive metastore federation, you are prompted to provide authorized paths to the cloud storage where the Hive metastore tables are stored. Any table that you want to access using Hive metastore federation must be covered by these paths. Databricks recommends that your authorized paths be sub-paths that are common across a large number of tables. For example, if you have tables at `s3://bucket/table1`, `s3://bucket/table2`, and `s3://bucket/table3`, you should provide `s3://bucket/` as an authorized path.

Authorized paths add an extra layer of security to foreign catalogs backed by Hive metastore federation. They enable the catalog owner to apply guardrails to the data that users can access using federation. This is useful if your Hive metastore allows users to update metadata and arbitrarily alter table locations, updates that would otherwise be synchronized into the foreign catalog. In this scenario, users could potentially redefine tables that they already have access to so that they point to new locations that they would otherwise not have access to.

### Example: Unsecured Hive metastore

The following example demonstrates how a malicious user could bypass Unity Catalog permissions and access sensitive data in a federated catalog by manipulating paths in an unsecured Hive metastore.

An admin sets up Hive metastore federation and grants Paul access to the `non_sensitive` schema in Unity Catalog. Paul does not have access to the `sensitive_table` schema in Unity Catalog.

![Foreign schema access diagram](<../_media/secure_hms_591b02_abe6dd.png>)

Although Unity Catalog is secure, the Hive metastore is not secure. Paul has the ability to change the path of the table `non_sensitive_table` in the Hive metastore to `s3://abc/def`. On the next refresh of the federated catalog, the path of the federated table in Unity Catalog is updated. Because Unity Catalog has a storage credential to access `s3://abc/def` already, and Paul has `SELECT` access, Paul can now access the data from the table `sensitive_table`.

![Unsecured Hive metastore diagram](<../_media/unsecured_hms_f0dbdc_a4dc8f.png>)

To add authorized paths at scale, you can use the following tools:

- [Unity Catalog Migration Assistant](https://databrickslabs.github.io/ucx/docs/reference/commands/#hms-hive-metastore-federation-commands) built-in helper functions
- Automation tools like Terraform
- Pre-built helper functions in the following notebook:

  #### Authorized paths helper functions

  [Get notebook](https://docs.databricks.com/notebooks/source/authorized-paths-helper-functions.html)

## Refresh metadata

Unity Catalog automatically refreshes metadata for foreign tables at query time. If the external catalog's schema changes, Unity Catalog fetches the latest metadata when the query runs. This behavior keeps the schema current and is optimal for most workloads.

However, Databricks recommends manually refreshing metadata in the following cases:

- To maintain consistency for foreign tables accessed by external engines. Paths that bypass Databricks Runtime don't trigger automatic refreshes, which can result in stale metadata.
- To improve performance for workloads where you want to avoid metadata refresh during query execution. Refreshing metadata proactively allows queries to run faster using cached metadata. This approach is especially useful immediately after creating a foreign catalog because the first query otherwise triggers a full refresh.

### Automate metadata refresh with Lakeflow Jobs

Schedule a periodic metadata refresh using a [Lakeflow Job](<../07_Data_Engineering/jobs.md>) with the [REFRESH FOREIGN](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-refresh-foreign) SQL command. For example:

```sql
-- Refresh an entire catalog
REFRESH FOREIGN CATALOG some_catalog;
-- Refresh a specific schema
REFRESH FOREIGN SCHEMA some_catalog.some_schema;
-- Refresh a specific table
REFRESH FOREIGN TABLE some_catalog.some_schema.some_table;
```

Configure the job to run at regular intervals depending on how often you anticipate external schema changes.

## Supported data sources

- [Legacy Databricks Hive metastore](<hms_federation_internal/_index.md>)
- [External Hive metastore](<hms_federation_external/_index.md>)

- [Salesforce Data 360](<salesforce_data_cloud_file_sharing.md>)
- [Snowflake](<snowflake_catalog_federation/_index.md>)
- [Palantir Foundry](<palantir_foundry/_index.md>)
- [Workday Data Connect](<workday_data_connect/_index.md>)

- [OneLake](<onelake/_index.md>)
