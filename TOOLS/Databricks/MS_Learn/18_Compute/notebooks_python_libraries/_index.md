---
id: "TOOLS/Databricks/MS_Learn/18_Compute/notebooks_python_libraries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook-scoped Python libraries

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage Python packages and notebook-scoped libraries in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries](https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Notebook-scoped libraries let you create, modify, save, reuse, and share custom Python environments that are specific to a notebook. When you install a notebook-scoped library, only the current notebook and any jobs associated with that notebook have access to that library. Other notebooks attached to the same cluster are not affected.

Notebook-scoped libraries do not persist across sessions. You must reinstall notebook-scoped libraries at the beginning of each session, or whenever the notebook is detached from a cluster.

Databricks recommends using the `%pip` magic command to install notebook-scoped Python libraries. On serverless notebooks running [environment version 5](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five) or above, you can also use [`%uv` commands](#uv-commands) to manage Python projects and packages.

You can use `%pip` in notebooks scheduled as jobs. If you need to manage the Python environment in a Scala, SQL, or R notebook, use the `%python` magic command in conjunction with `%pip`.

You might experience more traffic to the driver node when working with notebook-scoped library installs. See [Driver node size recommendations](#driver).

To install libraries for all notebooks attached to a cluster, use cluster libraries. See [Compute-scoped libraries](<../cluster_libraries.md>).

For a comprehensive overview of options available for installing Python libraries in Databricks, see [Python environment management](<../libraries/03_Python_environment_management.md#python-environment-management>).

## Sections (read in order)

1. [Manage libraries with `%uv` commands](<01_Manage_libraries_with_uv_commands.md>)
2. [Manage libraries with `%pip` commands](<02_Manage_libraries_with_pip_commands.md>)
3. [Install a private package with credentials managed by Databricks secrets with `%pip`](<03_Install_a_private_package_with_cre.md>)
