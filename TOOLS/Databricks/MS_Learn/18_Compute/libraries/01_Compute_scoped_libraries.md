---
id: "TOOLS/Databricks/MS_Learn/18_Compute/libraries/01_Compute_scoped_libraries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/libraries/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install libraries - Compute-scoped libraries

[← overview](<_index.md>) · [Notebook-scoped libraries →](<02_Notebook_scoped_libraries.md>) · section 1/4 of [Install libraries](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to make third-party or custom code available in Databricks using libraries. Learn about the different modes for installing libraries on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/libraries/](https://learn.microsoft.com/en-us/azure/databricks/libraries/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can install libraries on a compute resource so that they can be used by all notebooks and jobs running on the compute. Databricks supports Python, JAR, and R libraries. See [Compute-scoped libraries](<../cluster_libraries.md>).

You can install a compute-scoped library directly from the following sources:

- A [package repository](<../package_repositories.md>) such as PyPI, Maven, or CRAN
- [Workspace files](<../workspace_files_libraries.md>)
- Unity Catalog [volumes](<../volume_libraries.md>)
- A [cloud object storage](<../object_storage_libraries.md>) location
- A path on your local machine

Not all locations are supported for all types of libraries or all compute configurations. See [Recommendations for uploading libraries](#recommendations) for configuration recommendations.

Important

Libraries can be installed from DBFS when using Databricks Runtime 14.3 LTS and below. However, any workspace user can modify library files stored in DBFS. To improve the security of libraries in a Azure Databricks workspace, storing library files in the DBFS root is deprecated and disabled by default in Databricks Runtime 15.1 and above. See [Storing libraries in DBFS root is deprecated and disabled by default](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/15.1#libraries-dbfs-deprecation).

Instead, Databricks [recommends](<_index.md>) uploading all libraries, including Python libraries, JAR files, and Spark connectors, to workspace files or Unity Catalog volumes, or using library package repositories. If your workload does not support these patterns, you can also use libraries stored in cloud object storage.

For complete library support information, see [Python library support](#python-library-support), [Java and Scala library support](#jar-library-support), and [R library support](#r-library-support).

### Recommendations for uploading libraries

Databricks supports most configuration installations of Python, JAR, and R libraries, but there are some unsupported scenarios. It is recommended that you upload libraries to source locations that support installation onto compute with standard access mode (formerly shared access mode), as this is the recommended mode for all workloads. See [Access modes](<../configure/_index.md>). When scheduling jobs with standard access mode run the job with a [service principal](<../../25_Administration/best_practices/_index.md>).

Important

Only use compute with dedicated access mode (formerly single user access mode) if required functionality is not supported by standard access mode. No isolation shared access mode is a legacy configuration on Databricks that is not recommended.

The following table provides recommendations organized by Databricks Runtime version and Unity Catalog enablement.

| Configuration | Recommendation |
| --- | --- |
| Databricks Runtime 13.3 LTS and above with Unity Catalog | Install libraries on compute with [standard access mode](<../configure/_index.md>) from Unity Catalog [volumes](<../../06_Data_guides/volume_files/_index.md>) with GRANT READ for necessary users. If applicable, Maven coordinates and JAR library paths need to be added to the [allowlist](<../allowlist.md>). |
| Databricks Runtime 11.3 LTS and above without Unity Catalog | Install libraries from [workspace files](<../workspace_files_libraries.md>). (File size limit is 500 MB.) |
| Databricks Runtime 10.4 LTS and below | Install libraries from [cloud object storage](https://learn.microsoft.com/en-us/azure/databricks/archive/storage/connect-storage-index). |

### Python library support

The following table indicates Databricks Runtime version compatibility for Python wheel files for different compute access modes based on the library source location. See [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) and [Access modes](<../configure/_index.md>).

In Databricks Runtime 15.0 and above, you can use [requirements.txt files](https://pip.pypa.io/en/stable/reference/requirements-file-format/) to manage your Python dependencies. These files can be uploaded to any supported source location.

Note

Installing Python egg files is only supported on Databricks Runtime 13.3 LTS and below, and only for dedicated or no isolation shared access modes. In addition, you cannot install Python egg files on volumes or workspace files. Use Python wheel files or install packages from PyPI instead.

|  | Standard access mode | Dedicated access mode | No isolation shared access mode *(Legacy)* |
| --- | --- | --- | --- |
| **PyPI** | 13.3 LTS and above | All supported Databricks Runtime versions | All supported Databricks Runtime versions |
| **Workspace files** | 13.3 LTS and above | 13.3 LTS and above | 14.1 and above |
| **Volumes** | 13.3 LTS and above | 13.3 LTS and above | Not supported |
| **Cloud storage** | 13.3 LTS and above | All supported Databricks Runtime versions | All supported Databricks Runtime versions |
| **DBFS *(Not recommended)*** | Not supported | 14.3 and below | 14.3 and below |

### Java and Scala library support

The following table indicates Databricks Runtime version compatibility for JAR files for different compute access modes based on the library source location. See [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) and [Access modes](<../configure/_index.md>).

For details on how to deploy Scala JAR files on a Unity Catalog-enabled cluster in standard access mode, see [Tutorial: Run Scala code on serverless compute](<../../23_Developers/jar_compile.md>). Note that on Unity Catalog standard clusters, classes in JAR libraries must be in a named package, such as `com.databricks.MyClass`, or errors will occur when importing the library.

Note

Standard access mode requires an admin to add Maven coordinates and paths for JAR libraries to an `allowlist`. See [Allowlist libraries and init scripts on compute with standard access mode (formerly shared access mode)](<../allowlist.md>).

|  | Standard access mode | Dedicated access mode | No isolation shared access mode *(Legacy)* |
| --- | --- | --- | --- |
| **Maven** | 13.3 LTS and above | All supported Databricks Runtime versions | All supported Databricks Runtime versions |
| **Workspace files** | Not supported | Not supported | 14.1 and above |
| **Volumes** | 13.3 LTS and above | 13.3 LTS and above | Not supported |
| **Cloud storage** | 13.3 LTS and above | All supported Databricks Runtime versions | All supported Databricks Runtime versions |
| **DBFS *(Not recommended)*** | Not supported | 14.3 and below | 14.3 and below |

### R library support

The following table indicates Databricks Runtime version compatibility for CRAN packages for different compute access modes. See [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) and [Access modes](<../configure/_index.md>).

|  | Standard access mode | Dedicated access mode | No isolation shared access mode *(Legacy)* |
| --- | --- | --- | --- |
| **CRAN** | Not supported | All supported Databricks Runtime versions | All supported Databricks Runtime versions |

### Installer identity

When you install a library from Workspace files or Unity Catalog volumes, an identity may be associated with the installation depending on the compute access mode. The identity must have read access on the library file.

| Standard access mode | Dedicated access mode | No isolation shared access mode *(Legacy)* |
| --- | --- | --- |
| The identity of the user who installs the library | The identity of the dedicated principal | No identity |
