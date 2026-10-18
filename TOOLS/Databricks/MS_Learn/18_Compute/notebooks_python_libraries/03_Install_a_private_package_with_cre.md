---
id: "TOOLS/Databricks/MS_Learn/18_Compute/notebooks_python_libraries/03_Install_a_private_package_with_cre"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook-scoped Python libraries - Install a private package with credentials managed by Databricks secrets with `%pip`

[← Manage libraries with `%pip` commands](<02_Manage_libraries_with_pip_commands.md>) · [overview ↑](<_index.md>) · section 3/3 of [Notebook-scoped Python libraries](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to manage Python packages and notebook-scoped libraries in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries](https://learn.microsoft.com/en-us/azure/databricks/libraries/notebooks-python-libraries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

pip supports installing packages from private sources with [basic authentication](https://pip.pypa.io/en/stable/user_guide/#basic-authentication-credentials), including private version control systems and private package repositories, such as [Nexus](https://www.sonatype.com/nexus/repository-pro) and [Artifactory](https://jfrog.com/artifactory/). Secret management is available via the Databricks Secrets API, which allows you to store authentication tokens and passwords. Use the [DBUtils API](<../../23_Developers/databricks_utilities.md>) to access secrets from your notebook. Note that you can use `$variables` in magic commands.

To install a package from a private repository, specify the repository URL with the `--index-url` option to `%pip install` or add it to the `pip` config file at `~/.pip/pip.conf`.

```python
token = dbutils.secrets.get(scope="scope", key="key")
```

```bash
%pip install --index-url https://<user>:$token@<your-package-repository>.com/<path/to/repo> <package>==<version> --extra-index-url https://pypi.org/simple/
```

Similarly, you can use secret management with magic commands to install private packages from version control systems.

```python
token = dbutils.secrets.get(scope="scope", key="key")
```

```bash
%pip install git+https://<user>:$token@<gitprovider>.com/<path/to/repo>
```

## Install a package from DBFS with `%pip`

Important

Any workspace user can modify files stored in DBFS. Azure Databricks recommends storing files in workspaces or on Unity Catalog volumes.

You can use `%pip` to install a private package that has been saved on DBFS.

When you upload a file to DBFS, it automatically renames the file, replacing spaces, periods, and hyphens with underscores. For Python wheel files, `pip` requires that the name of the file use periods in the version (for example, 0.1.0) and hyphens instead of spaces or underscores, so these filenames are not changed.

```python
%pip install /Volumes/<catalog>/<schema>/<volume>/mypackage-0.0.1-py3-none-any.whl
```

## Install a package from a volume with `%pip`

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

With Databricks Runtime 13.3 LTS and above, you can use `%pip` to install a private package that has been saved to a volume.

When you upload a file to a volume, it automatically renames the file, replacing spaces, periods, and hyphens with underscores. For Python wheel files, `pip` requires that the name of the file use periods in the version (for example, 0.1.0) and hyphens instead of spaces or underscores, so these filenames are not changed.

```python
%pip install /Volumes/<catalog>/<schema>/<path-to-library>/mypackage-0.0.1-py3-none-any.whl
```

## Install a package stored as a workspace file with `%pip`

With Databricks Runtime 11.3 LTS and above, you can use `%pip` to install a private package that has been saved as a workspace file.

```python
%pip install /Workspace/<path-to-whl-file>/mypackage-0.0.1-py3-none-any.whl
```

## Save libraries in a requirements file

```python
%pip freeze > /Workspace/shared/prod_requirements.txt
```

Any subdirectories in the file path must already exist. If you run `%pip freeze > /Workspace/<new-directory>/requirements.txt`, the command fails if the directory `/Workspace/<new-directory>` does not already exist.

## Use a requirements file to install libraries

A [requirements file](https://pip.pypa.io/en/stable/user_guide/#requirements-files) contains a list of packages to be installed using `pip`. An example of using a requirements file is:

Note

We recommend moving away from unpinned `%pip install` commands as they are not compatible with Databricks Serverless compute architecture. Use `pin to ==<version>` instead.

```python
%pip install -r /Workspace/shared/prod_requirements.txt
```

See [Requirements File Format](https://pip.pypa.io/en/stable/reference/pip_install/#requirements-file-format) for more information on `requirements.txt` files.

## Driver node size recommendations

Using notebook-scoped libraries might result in more traffic to the driver node as it works to keep the environment consistent across executor nodes.

When you use a cluster with 10 or more nodes, Databricks recommends these specs as a minimum requirement for the driver node:

- For a 100 node CPU cluster, use Standard\_D8ds\_v5.
- For a 10 node GPU cluster, use Standard\_NC12.

For larger clusters, use a larger driver node.

## Differences between `%pip`, `%sh pip`, and `!pip`

`%sh` and `!` execute a shell command in a notebook; the former is a Databricks [auxiliary magic command](<../../20_Notebooks/notebooks_code/_index.md>) while the latter is a feature of IPython. `pip` is a shorthand for `%pip` when [automagic](https://ipython.readthedocs.io/en/stable/interactive/magics.html#magic-automagic) is enabled, which is the default in Azure Databricks Python notebooks.

On Databricks Runtime 11.3 LTS and above, `%pip`, `%sh pip`, and `!pip` all install a library as a notebook-scoped Python library. On Databricks Runtime 10.4 LTS and below, Databricks recommends using only `%pip` or `pip` to install notebook-scoped libraries. The behavior of `%sh pip` and `!pip` is not consistent in Databricks Runtime 10.4 LTS and below.

## Known issues

- On Databricks Runtime 9.1 LTS, notebook-scoped libraries are incompatible with batch streaming jobs. Databricks recommends using [cluster libraries](<../cluster_libraries.md>) or the [IPython kernel](<../../20_Notebooks/ipython_kernel.md>) instead.
