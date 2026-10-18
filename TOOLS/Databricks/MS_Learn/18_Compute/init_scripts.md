---
id: "TOOLS/Databricks/MS_Learn/18_Compute/init_scripts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/init-scripts/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are init scripts?

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/init-scripts/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use initialization (init) scripts to install packages and libraries, set system properties and environment variables, modify Apache Spark config parameters, and set other configurations on Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/init-scripts/](https://learn.microsoft.com/en-us/azure/databricks/init-scripts/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An init script (initialization script) is a shell script that runs during startup of each cluster node before the Apache Spark driver or executor JVM starts. This article provides recommendations for init scripts and configuration information if you must use them.

Note

This page describes init scripts on classic compute. Serverless compute does not support init scripts. To install packages or configure the Python environment on serverless compute, see [Configure the serverless environment](<dependencies/_index.md>).

## Recommendations for init scripts

Databricks recommends using built-in platform features instead of init scripts whenever possible. Widespread use of init scripts can slow migration to new Databricks Runtime versions and prevent adoption of some Databricks optimizations.

Important

If you need to migrate from init scripts on DBFS, see [Migrate init scripts from DBFS](#migrate).

The following Databricks features address some of the common use cases for init scripts:

- Use compute policies to set system properties, environmental variables, and Spark configuration parameters. See [Compute policy reference](<../25_Administration/policy_definition/_index.md>).
- Add libraries to compute policies. See [Add libraries to a policy](<../25_Administration/policies/_index.md>).

If you must use init scripts:

- Manage init scripts using compute policies or cluster-scoped init scripts rather than global init scripts. See [init script types](#init-script-types).
- Manage library installation for production and interactive environments using compute policies. Don't install libraries using init scripts. See [compute policies](<../25_Administration/policies/_index.md>).
- When you use an init script to install operating system packages with a package manager such as `apt-get`, pin specific package versions (for example, `apt-get install <package>=<version>`). Pinning versions keeps cluster environments reproducible and avoids unexpected changes.
- Use standard access mode (formerly shared access mode) for all workloads. Only use the dedicated access mode (formerly single user access mode)if required functionality is not supported by standard access mode.
- Use new Databricks Runtime versions and Unity Catalog for all workloads.

The following table provides recommendations organized by Databricks Runtime version and Unity Catalog enablement.

| Environment | Recommendation |
| --- | --- |
| Databricks Runtime 13.3 LTS and above with Unity Catalog | Store init scripts in Unity Catalog [volumes](<../06_Data_guides/volume_files/_index.md>). |
| Databricks Runtime 11.3 LTS and above without Unity Catalog | Store init scripts as [workspace files](<../06_Data_guides/workspace_init_scripts.md>). (File size limit is 500 MB.) |
| Databricks Runtime 10.4 LTS and below | Store init scripts using [cloud object storage](https://learn.microsoft.com/en-us/azure/databricks/archive/storage/connect-storage-index). |

## What types of init scripts does Azure Databricks support?

Azure Databricks supports two kinds of init scripts: cluster-scoped and global, but using cluster-scoped init scripts are recommended.

- **Cluster-scoped**: run on every cluster configured with the script. This is the recommended way to run an init script. See [Cluster-scoped init scripts](<cluster_scoped.md>).
- **Global**: run on all clusters in the workspace configured with dedicated access mode or no-isolation shared access mode. These init scripts can cause unexpected issues, such as library conflicts. Only workspace admin users can create global init scripts. See [Global init scripts](<global.md>).

Whenever you change any type of init script, you must restart all clusters affected by the script.

Global init-scripts run before cluster-scoped init scripts.

Important

Legacy global and legacy cluster-named init scripts run before other init scripts. These init scripts are end-of-life, but might be present in workspaces created before February 21, 2023. See [Cluster-named init scripts (legacy)](https://learn.microsoft.com/en-us/azure/databricks/archive/init-scripts/legacy-cluster-named) and [Global init scripts (legacy)](https://learn.microsoft.com/en-us/azure/databricks/archive/init-scripts/legacy-global).

## Where can init scripts be installed?

You can store and configure init scripts from workspace files, Unity Catalog volumes, and cloud object storage, but init scripts are not supported on all cluster configurations and not all files can be referenced from init scripts. For environment recommendations for init scripts, see [Recommendations for init scripts](#recommendations).

The following table indicates the support for init scripts based on the source location and the cluster access mode. The Databricks Runtime version listed is the minimum version required to use the combination. For information about cluster access modes, see [Access modes](<configure/10_Advanced_settings.md#access-modes>).

Note

Standard access mode requires an admin to add init scripts to an `allowlist`. See [Allowlist libraries and init scripts on compute with standard access mode (formerly shared access mode)](<allowlist.md>).

|  | Standard access mode | Single access mode | No-isolation shared access mode |
| --- | --- | --- | --- |
| **Workspace files** | Not supported | All supported Databricks Runtime versions. On versions below 11.3 LTS, init scripts that reference other workspace files are not supported. | All supported Databricks Runtime versions. |
| **Volumes** | 13.3 LTS and above | 13.3 LTS and above | Not supported |
| **Cloud storage** | 13.3 LTS and above | All supported Databricks Runtime versions | All supported Databricks Runtime versions |

## Migrate init scripts from DBFS

Warning

Init scripts on DBFS have reached end-of-life and can no longer be used. You must migrate your init scripts to a supported location before you can start compute. Store init scripts on Unity Catalog Volumes, as workspace files, or in cloud object storage.

Users that need to migrate init scripts from DBFS can use the following guides. Make sure you've identified the correct target for your configuration. See [Recommendations for init scripts](#recommendations).

- [Migrate init scripts from DBFS to volumes](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/azure-init-volumes.pdf)
- [Migrate init scripts from DBFS to workspace files](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/azure-init-workspace-files.pdf)
- [Migrate init scripts from DBFS to Azure Data Lake Storage](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/azure-init-adls.pdf)
