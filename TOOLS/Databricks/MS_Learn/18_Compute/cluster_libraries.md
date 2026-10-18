---
id: "TOOLS/Databricks/MS_Learn/18_Compute/cluster_libraries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/libraries/cluster-libraries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute-scoped libraries

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/libraries/cluster-libraries)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use and manage cluster-based libraries in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/libraries/cluster-libraries](https://learn.microsoft.com/en-us/azure/databricks/libraries/cluster-libraries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Cluster libraries can be used by all notebooks and jobs running on a cluster. This article details using the **Install library** UI in the Azure Databricks workspace.

Note

If you create compute using a policy that enforces library installations, you can't install or uninstall libraries on your compute. Workspace admins control all library management at the policy level.

You can install libraries to a cluster using the following approaches:

- Install a library for use with a specific cluster only.
- Install a library with the REST API. See the [Libraries API](https://docs.databricks.com/api/workspace/libraries/install).
- Install a library with Databricks CLI. See [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).
- Install a library using Terraform. See [Databricks Terraform provider](<../23_Developers/terraform/_index.md>) and [databricks\_library](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/library).

- Install a library by creating a cluster with a policy that defines library installations. See [Add libraries to a policy](<../25_Administration/policies/_index.md>).
- (Not recommended) Install a library using an init script that runs at cluster creation time. See [Install a library with an init script (legacy)](https://learn.microsoft.com/en-us/azure/databricks/archive/compute/libraries-init-scripts).

## Install a library on a cluster

To install a library on a cluster:

1. Click ![compute icon](<../_media/compute_icon_ab0f0a_621374.png>) **Compute** in the sidebar.
2. Click a cluster name.
3. Click the **Libraries** tab.
4. Click **Install New**.
5. The **Install library** dialog displays.
6. Select one of the **Library Source** options, complete the instructions that appear, and then click **Install**.

Important

Libraries can be installed from DBFS when using Databricks Runtime 14.3 LTS and below. However, any workspace user can modify library files stored in DBFS. To improve the security of libraries in a Azure Databricks workspace, storing library files in the DBFS root is deprecated and disabled by default in Databricks Runtime 15.1 and above. See [Storing libraries in DBFS root is deprecated and disabled by default](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/15.1#libraries-dbfs-deprecation).

Instead, Databricks [recommends](<libraries/_index.md>) uploading all libraries, including Python libraries, JAR files, and Spark connectors, to workspace files or Unity Catalog volumes, or using library package repositories. If your workload does not support these patterns, you can also use libraries stored in cloud object storage.

Not all cluster access modes support all library configurations. See [Compute-scoped libraries](<libraries/_index.md>).

| Library source | Instructions |
| --- | --- |
| **Workspace** | Select a workspace file or upload a Whl, zipped wheelhouse (with `*.wheelhouse.whl` extension), JAR, ZIP, tar, or requirements.txt file. See [Install libraries from workspace files](<workspace_files_libraries.md>) |
| **Volumes** | Select a Whl, JAR, or requirements.txt file from a volume. See [Install libraries from a volume](<volume_libraries.md>). |
| **File Path/ADLS** | Select the library type and provide the full URI to the library object (for example: `/Workspace/path/to/library.whl`, `/Volumes/path/to/library.whl`, or `abfss://container-name@storage-account-name.dfs.core.windows.net/path/to/library.whl`). See [Install libraries from object storage](<object_storage_libraries.md>). |
| **PyPI** | Enter a PyPI package name. See [PyPI package](<package_repositories.md#pypi-libraries>). |
| **Maven** | Specify a Maven coordinate. See [Maven or Spark package](<package_repositories.md#maven-libraries>). |
| **CRAN** | Enter the name of a package. See [CRAN package](<package_repositories.md#cran-libraries>). |
| **DBFS** (Not recommended) | Load a JAR or Whl file to the DBFS root. This is not recommended, as files stored in DBFS can be modified by any workspace user. |

When you install a library on a cluster, a notebook already attached to that cluster will not immediately see the new library. You must start a new session for the notebook to see the new library.

Note

A library that has taken more than 2 hours to install will be marked as failed.

## Install a library using a policy

If you create a cluster using a policy that enforces library installation, specified libraries automatically install on your cluster. You cannot install additional libraries or uninstall any libraries.

Workspace admins can add libraries to policies, allowing them to manage and enforce library installations on all compute that uses the policy. For admin instructions, see [Add libraries to a policy](<../25_Administration/policies/_index.md>).

## Uninstall a library from a cluster

Note

When you uninstall a library from a cluster, the library is removed only when you restart the cluster. Until you restart the cluster, the status of the uninstalled library appears as **Uninstall pending restart**.

To uninstall a library you can use the cluster UI:

1. Click ![compute icon](<../_media/compute_icon_ab0f0a_621374.png>) **Compute** in the sidebar.
2. Click a cluster name.
3. Click the **Libraries** tab.
4. Select the checkbox next to the cluster you want to uninstall the library from, click **Uninstall**, then **Confirm**. The Status changes to **Uninstall pending restart**.

Click **Restart** and **Confirm** to uninstall the library. The library is removed from the cluster's Libraries tab.

## View the libraries installed on a cluster

1. Click ![compute icon](<../_media/compute_icon_ab0f0a_621374.png>) **Compute** in the sidebar.
2. Click the cluster name.
3. Click the **Libraries** tab. For each library, the tab displays the name and version, type, [install status](https://docs.databricks.com/api/workspace/libraries), and, if uploaded, the source file.

## Update a cluster-installed library

To update a cluster-installed library, uninstall the old version of the library and install a new version.

Note

Requirements.txt files do not require uninstalling and restarting. If you have modified the contents of a requirements.txt file, you can simply reinstall it to update the contents of the installed file.
