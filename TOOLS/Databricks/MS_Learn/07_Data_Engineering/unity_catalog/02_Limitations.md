---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unity_catalog/02_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Unity Catalog with pipelines - Limitations

[← Requirements](<01_Requirements.md>) · [Use Hive metastore and Unity Catalog pipelines together →](<03_Use_Hive_metastore_and_Unity_Catal.md>) · section 2/9 of [Use Unity Catalog with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Configure Lakeflow pipelines with Unity Catalog: requirements, Unity Catalog and Hive metastore sources, permissions, lineage, and row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/ldp/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following are limitations when using Unity Catalog with pipelines:

- By default, only the pipeline owner and workspace admins can view the driver logs from the compute that runs a Unity Catalog-enabled pipeline. To allow other users to access the driver logs, see [Allow non-admin users to view the driver logs from a Unity Catalog-enabled pipeline](<../privileges.md#driver-log-permissions>).
- Existing pipelines that use the Hive metastore cannot be upgraded to use Unity Catalog. To migrate an existing pipeline that writes to Hive metastore, you must create a new pipeline and re-ingest data from the data source(s). See [Create a Unity Catalog pipeline by cloning a Hive metastore pipeline](<../clone_hms_to_uc/_index.md>).

- You cannot create a Unity Catalog-enabled pipeline in a workspace attached to a metastore that was created during the Unity Catalog Public Preview. See [Upgrade to privilege inheritance](https://learn.microsoft.com/en-us/azure/databricks/archive/unity-catalog/upgrade-privilege-model).

- JARs are not supported. Only third-party Python libraries are supported. See [Manage Python dependencies for pipelines](<../external_dependencies.md>).
- Data manipulation language (DML) queries that modify the schema of a streaming table are not supported.
- A materialized view created in a pipeline cannot be used as a streaming source outside of that pipeline, for example, in another pipeline or a downstream notebook.
- Data for materialized views and streaming tables are stored in the storage location for the containing schema. If a schema storage location is not specified, tables are stored in the catalog storage location. If schema and catalog storage locations are not specified, tables are stored in the root storage location of the metastore.
- The Catalog Explorer **History** tab does not show history for materialized views.
- The `LOCATION` property is not supported when defining a table.
- Unity Catalog-enabled pipelines cannot publish to the Hive metastore.
- [Global init scripts](<../../18_Compute/global.md>) are not supported. Databricks recommends using the pipeline **Environment** settings to install dependencies. On classic compute, you can use [cluster-scoped init scripts](<../../18_Compute/cluster_scoped.md>), but Databricks recommends the **Environment** settings instead. Serverless pipelines do not support init scripts. See [Manage Python dependencies for pipelines](<../external_dependencies.md>).
- Creating Unity Catalog user-defined functions (UDFs) within a pipeline is not supported. You can call existing Unity Catalog UDFs in your pipeline queries. See [SQL and Python user-defined functions (UDFs) in Unity Catalog](<../../23_Developers/unity_catalog/_index.md>).

- Python UDF support is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Note

The underlying files supporting materialized views might include data from upstream tables (including possible personally identifiable information) that do not appear in the materialized view definition. This data is automatically added to the underlying storage to support incremental refreshing of materialized views.

Because the underlying files of a materialized view might risk exposing data from upstream tables not part of the materialized view schema, Databricks recommends not sharing the underlying storage with untrusted downstream consumers.

For example, suppose a materialized view definition includes a `COUNT(DISTINCT field_a)` clause. Even though the materialized view definition only includes the aggregate `COUNT DISTINCT` clause, the underlying files contain a list of the actual values of `field_a`.
