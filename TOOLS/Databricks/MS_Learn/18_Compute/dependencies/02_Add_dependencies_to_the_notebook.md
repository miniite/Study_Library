---
id: "TOOLS/Databricks/MS_Learn/18_Compute/dependencies/02_Add_dependencies_to_the_notebook"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure the serverless environment - Add dependencies to the notebook

[← Select a base environment](<01_Select_a_base_environment.md>) · [Use AI Runtime (serverless GPU) →](<03_Use_AI_Runtime_serverless_GPU.md>) · section 2/7 of [Configure the serverless environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to manage the environment, dependencies, memory size, and serverless usage policy in your serverless notebooks and job tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/dependencies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Because serverless does not support compute policies or init scripts, you must install custom dependencies using the **Environment** side pane. You can install dependencies individually or use a shareable base environment to install multiple dependencies at once.

Azure Databricks caches your notebook's virtual environment, so dependencies don't reinstall every time you reopen a notebook or resume after inactivity. Job tasks that share the same dependency set also benefit from this cache within a run.

To individually install a dependency:

1. In the notebook UI, click the **Environment** side pane ![environment](<../../_media/serverless_environment_icon_aaba6b_b87a17.png>).
2. In the **Dependencies** section, enter the path of the dependency in the field then click **+Add dependency**. You can specify a dependency in any format that is valid in a [requirements.txt](https://pip.pypa.io/en/stable/reference/requirements-file-format/) file. Python wheel files or Python projects (for example, the directory containing a `pyproject.toml` or a `setup.py`) can be located in workspace files or Unity Catalog volumes.

   - If using a workspace file, the path should be absolute and start with `/Workspace/`.
   - If using a file in a Unity Catalog volume, the path should be in the following format: `/Volumes/<catalog>/<schema>/<volume>/<path>.whl`.
3. Click **Apply** to install the dependencies and restart the Python process.

Important

Do not install PySpark or any library that installs PySpark as a dependency on your serverless notebooks. Doing so will stop your session and result in an error. If this occurs, remove the library and [reset your environment](#reset).

To view installed dependencies, click the **Installed** tab in the **Environments** side pane. Open the pip installation logs for the notebook environment by clicking **pip logs** at the bottom of the pane.

Note

Serverless compute does not guarantee a specific CPU architecture. A notebook or job can run on either `aarch64` or `x86_64`, and the architecture can change between runs. Because a dependency might install on a different architecture than the one it was built for, your dependencies must support every architecture the compute might use.

If a dependency is a Python wheel with native (C) extensions, its prebuilt binary is architecture-specific. A wheel built for one architecture fails to install on another, returning an error. To avoid this, use pure-Python wheels (tagged `py3-none-any`) where possible, or include both `aarch64` and `x86_64` wheel variants and constrain each to its architecture with a [`platform_machine` environment marker](https://packaging.python.org/en/latest/specifications/dependency-specifiers/#environment-markers).

Note

Azure Databricks resolves and installs dependencies before your notebook or task code runs. Code in a notebook cell cannot change how dependencies are fetched. Serverless compute also does not support compute-scoped environment variables, so proxy settings applied at runtime have no effect on dependency installation. To install from a private or authenticated package repository, specify `index-url` or `extra-index-url` in the dependency specification. You can also ask a workspace admin to configure the repository as a default package repository. See [Configure default package repositories](<../../25_Administration/default_package_repositories.md>).

### Configure default package repositories

Workspace admins can configure private or authenticated package repositories as the default pip source for serverless notebooks and jobs. This lets users install packages from internal repositories without specifying `index-url` or `extra-index-url`. See [Configure default package repositories](<../../25_Administration/default_package_repositories.md>).

### Create a custom environment specification

You can create and reuse custom environment specifications.

1. In a serverless notebook, select a base environment and install any dependencies you want.
2. Click the kebab menu button ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) at the bottom of the environment pane then click **Export environment**.
3. Save the specification as a Workspace file or in a Unity Catalog volume. Make sure you have permission to write to the destination, or the export fails with a `Forbidden` error.

To use your custom environment specification in a notebook, select **Custom** from the **Base environment** drop-down menu, then use the folder ![Folder icon.](<../../_media/foldericon_667de9_c56b41.svg>) to select your YAML file.

### Create common tools to share across your workspace

This example stores a utility in a workspace file and installs it as a serverless notebook dependency:

1. Create a folder with the following structure. Make sure other users have read access to this path:

   ```shell
   helper_utils/
   ├── helpers/
   │   └── __init__.py   # your common functions live here
   ├── pyproject.toml
   ```
2. Populate `pyproject.toml` like this:

   ```python
   [project]
   name = "common_utils"
   version = "0.1.0"
   ```
3. Add a function to the `init.py` file. For example:

   ```python
   def greet(name: str) -> str:
       return f"Hello, {name}!"
   ```
4. In the notebook UI, click the **Environment** side pane ![Environment icon.](<../../_media/slidersicon_6a6c6b_48efa1.svg>).
5. In the **Dependencies** section, click **Add Dependency** then enter the path of your util file. For example: `/Workspace/helper_utils`.
6. Click **Apply**.

You can now use the function in your notebook:

```python
from helpers import greet
print(greet('world'))
```

This outputs as:

```text
Hello, world!
```
