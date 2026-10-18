---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/write_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/files/write-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Where does Azure Databricks write data?

**Learn page** · `faq` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/files/write-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn where Azure Databricks writes data files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/files/write-data](https://learn.microsoft.com/en-us/azure/databricks/files/write-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article details locations where Azure Databricks writes data during everyday operations and configurations. Because Azure Databricks has a suite of tools that span many technologies and interact with cloud resources in a shared-responsibility model, the default locations used to store data vary based on the execution environment, configurations, and libraries.

The information in this article is meant to help you understand default paths for various operations and how configurations might alter these defaults. For guidance on configuring and controlling access to data, see [Data governance with Unity Catalog](<../27_Unity_Catalog/data_governance.md>).

To learn about configuring object storage and other data sources, see [Connect to data sources and external services](<connect.md>).

## What is object storage?

In cloud computing, object storage or blob storage refers to storage containers that maintain data as objects, with each object consisting of data, metadata, and a globally unique resource identifier (URI). Object storage data manipulation operations are often limited to creating, reading, updating, and deleting (CRUD) through a REST API interface. Some object storage offerings include features like versioning and lifecycle management. Object storage has the following benefits:

- High availability, durability, and reliability.
- Lower storage costs compared to most other storage options.
- Infinitely scalable (limited by the total amount of storage available in a given cloud region).

Most cloud-based data lakes are built on top of open source data formats in cloud object storage.

## How does Azure Databricks use object storage?

Object storage is the main form of storage used by Azure Databricks for most operations. You configure access to cloud object storage using Unity Catalog storage credentials and external locations. These locations are then used to store data files backing tables and volumes. See [Connect to cloud object storage using Unity Catalog](<cloud_storage/_index.md>).

Unless you specifically configure a table against an external data system, all tables created in Azure Databricks store data in cloud object storage.

Delta Lake files stored in cloud object storage provide the data foundation for a Databricks lakehouse.

## What is block storage?

In cloud computing, block storage or disk storage refers to storage volumes that correspond to traditional hard disk drives (HDDs) or solid-state drives (SSDs), also known as “hard drives.” When deploying block storage in a cloud computing environment, a logical partition of one or more physical drives is typically deployed. Implementations vary slightly between product offerings and cloud vendors, but the following characteristics are usually found across implementations:

- All virtual machines (VMs) require an attached block storage volume.
- Files and programs installed to a block storage volume persist as long as the block storage volume persists.
- Block storage volumes are often used for temporary data storage.
- Block storage volumes attached to VMs are usually deleted alongside VMs.

## How does Azure Databricks use block storage?

When you turn on compute resources, Azure Databricks configures and deploys VMs and attaches block storage volumes. This block storage is used to store ephemeral data files for the lifetime of the compute resource. These files include the operating system, installed libraries, and data used by the [disk cache](<../21_Tables/disk_cache.md>). While Apache Spark uses block storage in the background for efficient parallelization and data loading, most code run on Azure Databricks does not directly save or load data to block storage.

You can run arbitrary code, such as Python or Bash commands that use the block storage attached to your driver node. See [Work with files in ephemeral storage attached to the driver node](<files_9adc0c/_index.md>).

## Where does Unity Catalog store data files?

Unity Catalog relies on administrators to configure relationships between cloud storage and relational objects. The exact location where data resides depends on how administrators have configured relations.

Data written or uploaded to objects governed by Unity Catalog is stored in one of the following locations:

- A managed storage location associated with a metastore, catalog, or schema. Data written or uploaded to managed tables and managed volumes use managed storage. See [Specify a managed storage location in Unity Catalog](<managed_storage.md>).
- An external location configured with storage credentials. Data written or uploaded to external tables and external volumes use external storage. See [Connect to cloud object storage using Unity Catalog](<cloud_storage/_index.md>).

## Where does Databricks SQL store data backing tables?

When you run a `CREATE TABLE` statement with Databricks SQL configured with Unity Catalog, the default behavior is to store data files in a managed storage location configured with Unity Catalog. See [Where does Unity Catalog store data files?](#uc).

The legacy `hive_metastore` catalog follows different rules. See [Work with the legacy Hive metastore alongside Unity Catalog](<../27_Unity_Catalog/hive_metastore/_index.md>).

## Where do Lakeflow pipelines store data files?

Databricks recommends using Unity Catalog when creating Lakeflow pipelines. Data is stored in directories in the managed storage location associated with the target schema.

You can optionally configure Lakeflow pipelines using Hive metastore. When configured with Hive metastore, you can specify a storage location on DBFS or cloud object storage. If you do not specify a location, a location on the DBFS root is assigned to your pipeline.

## Where does Apache Spark write data files?

Databricks recommends using object names with Unity Catalog for reading and writing data. You can also write files to Unity Catalog volumes using the following pattern: `/Volumes/<catalog>/<schema>/<volume>/<path>/<file-name>`. You must have sufficient privileges to upload, create, update, or insert data to Unity Catalog-governed objects.

You can optionally use universal resource indicators (URIs) to specify paths to data files. URIs vary depending on the cloud provider. You must also have write permissions configured for your current compute resource to write to cloud object storage.

Azure Databricks uses the Databricks File System to map Apache Spark read and write commands back to cloud object storage. Each Azure Databricks workspace has a DBFS root storage location configured in the cloud account allocated for the workspace, which all users can access for reading and writing data. Databricks does not recommend using the DBFS root to store any production data. See [What is DBFS?](<dbfs.md>) and [Recommendations for working with DBFS root](<dbfs_root.md>).

## Where does pandas write data files on Azure Databricks?

In Databricks Runtime 14.0 and above, the default current working directory (CWD) for all local Python read and write operations is the directory containing the notebook. If you provide only a filename when saving a data file, pandas saves that data file as a workspace file parallel to your currently running notebook.

Not all Databricks Runtime versions support workspace files, and some Databricks Runtime versions have differing behavior depending on whether you use notebooks or Git folders. See [What is the default current working directory?](<cwd_dbr_14.md>).

## Where should I write temporary files on Azure Databricks?

If you must write temporary files you do not want to keep after the cluster is shut down, writing the temporary files to `$TEMPDIR` yields better performance than writing to the current working directory (CWD) if the CWD is in the workspace filesystem. You can also avoid exceeding branch size limits if the code runs in a Repo. For more information, see [File and repo limits](<../23_Developers/limits/_index.md>).

Write to `/local_disk0` if the amount of data to be written is large and you want the storage to autoscale.

Warning

You can only write to `/local_disk0` on compute with dedicated access mode (single user) or no-isolation access mode. On compute with standard access mode (formerly shared) and on serverless compute, writing to `/local_disk0` fails with a permissions error.

To write large amounts of temporary data on any compute type, Databricks recommends writing to a Unity Catalog volume or to cloud object storage. To write temporary files that other users cannot read, write to your home directory (`$HOME`). Databricks does not recommend writing sensitive temporary files to `/tmp`, because all users on the compute can read them.
