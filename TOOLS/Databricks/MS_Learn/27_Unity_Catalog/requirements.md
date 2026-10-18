---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/requirements"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog requirements and limitations

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/requirements)

<!-- explainer:start -->
> **From Microsoft Learn** - System requirements, supported file formats, naming constraints, and known limitations for Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/requirements](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/requirements); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes the compute requirements, supported file formats, naming constraints, and known limitations for Unity Catalog.

## Region support

All regions support Unity Catalog. For details, see [Azure Databricks regions](https://learn.microsoft.com/en-us/azure/databricks/resources/supported-regions).

## Compute requirements

Unity Catalog is supported on clusters that run Databricks Runtime 11.3 LTS or above. Unity Catalog is supported by default on all [SQL warehouse](<../18_Compute/sql_warehouse.md>) compute versions.

Clusters running on earlier versions of Databricks Runtime do not provide support for all Unity Catalog GA features and functionality.

To access data in Unity Catalog, clusters must be configured with the correct *access mode*. Unity Catalog is secure by default. If a cluster is not configured with standard or dedicated access mode, the cluster can't access data in Unity Catalog. See [Access modes](<../18_Compute/configure/_index.md>).

For detailed information about Unity Catalog functionality changes in each Databricks Runtime version, see the [release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).

## File format support

Unity Catalog supports the following table formats:

- [Managed tables](<../21_Tables/managed/_index.md>) must use the `delta` or `iceberg` table format.
- [External tables](<../21_Tables/external.md>) can use `delta`, `CSV`, `JSON`, `avro`, `parquet`, `ORC`, or `text`.

## Securable object naming requirements

The following limitations apply for all object names in Unity Catalog:

- Object names cannot exceed 255 characters.
- The following special characters are not allowed:
  - Period (`.`)
  - Space ()
  - Forward slash (`/`)
  - All ASCII control characters (00-1F hex)
  - The DELETE character (7F hex)
- Unity Catalog stores all object names as lowercase.
- When referencing UC names in SQL, you must use backticks to escape names that contain special characters such as hyphens (`-`).

Note

Column names can use special characters, but the name must be escaped with backticks in all SQL statements if special characters are used. Unity Catalog preserves column name casing, but queries against Unity Catalog tables are case-insensitive.

## Limitations

Unity Catalog has the following limitations. Some of these are specific to older Databricks Runtime versions and compute access modes.

Structured Streaming workloads have additional limitations, depending on Databricks Runtime and access mode. See [Standard compute requirements and limitations](<../18_Compute/standard_limitations/_index.md>) and [Dedicated compute requirements and limitations](<../18_Compute/dedicated_limitations.md>).

Databricks releases new functionality that shrinks this list regularly.

- Groups that were previously created in a workspace (that is, workspace-level groups) cannot be used in Unity Catalog `GRANT` statements. This is to ensure a consistent view of groups that can span across workspaces. To use groups in `GRANT` statements, create your groups at the account level and update any automation for principal or group management (such as SCIM, Okta and Microsoft Entra ID connectors, and Terraform) to reference account endpoints instead of workspace endpoints. See [Group sources](<../25_Administration/groups.md#sources>).
- Workloads in R do not support the use of dynamic views for row-level or column-level security on compute running Databricks Runtime 15.3 and below.
  - Use a dedicated compute resource running Databricks Runtime 15.4 LTS or above for workloads in R that query dynamic views. Such workloads also require a workspace that is enabled for serverless compute. For details, see [Fine-grained access control on dedicated compute](<../18_Compute/single_user_fgac/_index.md>).
- A managed table can be shallow cloned to another managed table on Databricks Runtime 13.3 LTS and above. An external table can be shallow cloned to another external table on Databricks Runtime 14.2 and above. A managed table cannot be shallow cloned to an external table. Also, an external table cannot be shallow cloned to a managed table. For more information, see [Shallow clone for Unity Catalog tables](<../21_Tables/clone_unity_catalog/_index.md>).
- Bucketing is not supported for Unity Catalog tables. If you run commands that try to create a bucketed table in Unity Catalog, it will throw an exception.
- Writing to the same path or Delta Lake table from workspaces in multiple regions can lead to unreliable performance if some clusters access Unity Catalog and others do not.
- Manipulating partitions for external tables using commands like `ALTER TABLE ADD PARTITION` requires partition metadata logging to be enabled. See [Partition discovery for external tables](<../21_Tables/external_partition_discovery.md>).
- When using overwrite mode for tables not in Delta format, the user must have the CREATE TABLE privilege on the parent schema and must be the owner of the existing object OR have the MODIFY privilege on the object.
- Python UDFs are not supported in Databricks Runtime 12.2 LTS and below. This includes UDAFs, UDTFs, and Pandas on Spark (`applyInPandas` and `mapInPandas`). Python scalar UDFs are supported in Databricks Runtime 13.3 LTS and above.
- Scala UDFs are not supported in Databricks Runtime 14.1 and below on compute with standard access mode. Scalar UDFs are supported in Databricks Runtime 14.2 and above on compute with standard access mode.
- On dedicated compute, workloads that access Unity Catalog data must use a supported thread pool in `org.apache.spark.util.ThreadUtils`, such as `ThreadUtils.newDaemonFixedThreadPool` or `ThreadUtils.newDaemonCachedThreadPool`. Other thread pools are not supported, including `ForkJoinPool`, Scala parallel collections such as `.par`, `ThreadUtils.newForkJoinPool`, and any `ScheduledExecutorService` thread pool.

- Azure diagnostic logs only log Unity Catalog events at the workspace level. To view account-level actions, you must use the audit log system table. See [Audit log system table reference](<../25_Administration/audit_logs.md>).

Models registered in Unity Catalog have additional limitations. See [Limitations](<../15_Machine_learning/manage_model_lifecycle/14_Limitations.md#limitations>).

## Resource quotas

Unity Catalog enforces resource quotas on all securable objects. These quotas are listed in [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits). If you expect to exceed these resource limits, contact your Azure Databricks account team.

You can monitor your quota usage using the Unity Catalog resource quotas APIs. See [Monitor your usage of Unity Catalog resource quotas](https://learn.microsoft.com/en-us/azure/databricks/resources/manage-resource-quotas).
