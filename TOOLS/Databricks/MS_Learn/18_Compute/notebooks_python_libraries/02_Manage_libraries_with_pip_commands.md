---
id: "TOOLS/Databricks/MS_Learn/18_Compute/notebooks_python_libraries/02_Manage_libraries_with_pip_commands"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook-scoped Python libraries - Manage libraries with `%pip` commands

[← Manage libraries with `%uv` commands](<01_Manage_libraries_with_uv_commands.md>) · [Install a private package with credentials managed by Databricks secrets with `%pip` →](<03_Install_a_private_package_with_cre.md>) · section 2/3 of [Notebook-scoped Python libraries](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to manage Python packages and notebook-scoped libraries in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries](https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `%pip` command is equivalent to the [pip](https://pip.pypa.io/en/stable/user_guide/) command and supports the same API. The following sections show examples of how you can use `%pip` commands to manage your environment. For more information on installing Python packages with `pip`, see the [pip install documentation](https://pip.pypa.io/en/stable/reference/pip_install/) and related pages.

Important

- `%pip` commands do not automatically restart the Python process. If you install a new package or update an existing package, you may need to use `dbutils.library.restartPython()` to see the new packages. See [Restart the Python process on Azure Databricks](<../restart_python_process.md>).
- Upgrading, modifying, or uninstalling core Python packages (such as IPython) with `%pip` may cause some features to stop working as expected. If you experience such problems, reset the environment by restarting the cluster or starting a new session.

## Install a library with `%pip`

```python
%pip install matplotlib==3.8.4
```

## Install a Python wheel package with `%pip`

```python
%pip install /path/to/my_package.whl
```

## Uninstall a library with `%pip`

Note

You cannot uninstall a library that is included in [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) or a library that has been installed as a [cluster library](<../cluster_libraries.md>). If you have installed a different library version than the one included in Databricks Runtime or the one installed on the cluster, you can use `%pip uninstall` to revert the library to the default version in Databricks Runtime or the version installed on the cluster, but you cannot use a `%pip` command to uninstall the version of a library included in Databricks Runtime or installed on the cluster.

```python
%pip uninstall -y matplotlib
```

The `-y` option is required.

## Install a library from a version control system with `%pip`

```python
%pip install git+https://github.com/databricks/databricks-cli
```

You can add parameters to the URL to specify things like the version or git subdirectory. See the [VCS support](https://pip.pypa.io/en/stable/topics/vcs-support/) for more information and for examples using other version control systems.
