---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/dbfs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dbfs/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is DBFS?

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dbfs/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Databricks File System (DBFS), a distributed file system mounted into an Azure Databricks workspace and available on Azure Databricks clusters
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dbfs/](https://learn.microsoft.com/en-us/azure/databricks/dbfs/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Both DBFS root and DBFS mounts are deprecated and not recommended by Databricks. New accounts are provisioned without access to these features. Databricks recommends using Unity Catalog [volumes](<volumes/_index.md>), [external locations](<cloud_storage/_index.md>), or [workspace files](<files_9adc0c/_index.md>) instead.

The term *DBFS* is used to describe two parts of the platform:

- DBFS root
- DBFS mounts

## What is the Databricks File System?

The term *DBFS* comes from Databricks File System, which describes the distributed file system used by Azure Databricks to interact with cloud-based storage.

The underlying technology associated with DBFS is still part of the Azure Databricks platform. For example, `dbfs:/` is an optional scheme when interacting with Unity Catalog volumes.

Past and current warnings and caveats about DBFS only apply to the DBFS root or DBFS mounts.

## How does DBFS work with Unity Catalog?

Databricks recommends using Unity Catalog to manage access to all data.

Unity Catalog adds the concepts of external locations, storage credentials, and volumes to help organizations provide the least privileged access to data in cloud object storage.

Some security configurations provide direct access to Unity Catalog-managed resources and DBFS, primarily for organizations that have completed migrations or partially migrated to Unity Catalog. See [Best practices for DBFS and Unity Catalog](<unity_catalog.md>).

## What is the DBFS root?

The *DBFS root* is a storage location provisioned during workspace creation in the cloud account containing the Azure Databricks workspace. For details on Databricks File System root configuration and deployment, see [Workspace storage](<../17_Architecture/high_level_architecture.md#storage>).

Databricks does not recommend storing production data, libraries, or scripts in DBFS root. See [Recommendations for working with DBFS root](<dbfs_root.md>).

To configure customer-managed keys for the storage account that includes the DBFS root, see [Customer-managed keys for DBFS root](<../26_Security_compliance/customer_managed_keys_dbfs.md>).

To limit network access to the storage account that includes the DBFS root, see [Enable firewall support for your workspace storage account](<../26_Security_compliance/firewall_support/_index.md>).

## Mount object storage

Note

DBFS mounts are deprecated. Databricks recommends using Unity Catalog volumes. See [What are Unity Catalog volumes?](<volumes/_index.md>).

Mounting object storage to DBFS allows you to access objects in object storage as if they were on the local file system. Mounts store Hadoop configurations necessary for accessing storage. For more information, see [Mounting cloud object storage on Azure Databricks](<mounts.md>).
