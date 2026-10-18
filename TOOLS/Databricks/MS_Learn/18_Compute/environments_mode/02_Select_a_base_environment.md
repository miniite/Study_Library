---
id: "TOOLS/Databricks/MS_Learn/18_Compute/environments_mode/02_Select_a_base_environment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/environments-mode"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage dependencies using environments - Select a base environment

[← Requirements + Set the dependency mode](<01_Requirements_Set_the_dependency_mo.md>) · [Use environments in a job →](<03_Use_environments_in_a_job.md>) · section 2/3 of [Manage dependencies using environments](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use environments to manage dependencies at the workload level on classic compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/environments-mode](https://learn.microsoft.com/en-us/azure/databricks/compute/environments-mode); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A base environment determines the pre-installed libraries and environment version available for your notebook. The **Base environment** selector in the **Environment** side pane is where you choose your environment. Databricks recommends using the latest version to get the most up-to-date notebook features. To see details on each environment version, see [Environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/).

The **Base environment** selector includes the following options:

- **Standard**: The default base environment with Databricks-provided libraries.
- **ML**: A base environment with the Python and system packages from Databricks Runtime for Machine Learning pre-installed.
- **More**: Expands to show additional options:
  - Previous versions of Standard and ML environments.
  - **Custom**: Specify a custom environment using a YAML file.
- **Workspace environments**: Lists all compatible base environments configured for your workspace by workspace admins.

### Add dependencies to the notebook

Azure Databricks caches your notebook's virtual environment, so dependencies don't reinstall every time you reopen a notebook or resume after inactivity.

To individually install a dependency:

1. In the **Dependencies** section, enter the path of the dependency in the field then click **+Add dependency**. You can specify a dependency in any format that is valid in a [requirements.txt](https://pip.pypa.io/en/stable/reference/requirements-file-format/) file. Python wheel files or Python projects (for example, the directory containing a `pyproject.toml` or a `setup.py`) can be located in workspace files or Unity Catalog volumes.

   - If using a workspace file, the path should be absolute and start with `/Workspace/`.
   - If using a file in a Unity Catalog volume, the path should be in the following format: `/Volumes/<catalog>/<schema>/<volume>/<path>.whl`.
2. Click **Apply** to install the dependencies and restart the Python process.

Important

Do not install PySpark or any library that installs PySpark as a dependency on your notebooks. Doing so will stop your session and result in an error. If this occurs, remove the library and reset your environment.

To view installed dependencies, click the **Installed** tab in the **Environment** side pane. Open the pip installation logs for the notebook environment by clicking **pip logs** at the bottom of the pane.
