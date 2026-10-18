---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_python/02_Get_started_with_the_Databricks_SD"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Python - Get started with the Databricks SDK for Python

[← Requirements](<01_Requirements.md>) · [Authenticate the Databricks SDK for Python with your Azure Databricks account or workspace →](<03_Authenticate_the_Databricks_SDK_fo.md>) · section 2/8 of [Databricks SDK for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to use the Databricks SDK for Python to automate Databricks operations using Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to get started with the Databricks SDK for Python from your local development machine. To use the Databricks SDK for Python from within an Azure Databricks notebook, skip ahead to [Use the Databricks SDK for Python from an Azure Databricks notebook](#notebook).

1. On your development machine with Azure Databricks authentication configured, Python already installed, and your Python virtual environment already activated, install the [databricks-sdk](https://pypi.org/project/databricks-sdk/) package (and its dependencies) from the Python Package Index (PyPI), as follows:

   ### Venv

   Use `pip` to install the `databricks-sdk` package. (On some systems, you might need to replace `pip3` with `pip`, here and throughout.)

   ```bash
   pip3 install databricks-sdk
   ```

   ### Poetry

   ```bash
   poetry add databricks-sdk
   ```

   To install a specific version of the `databricks-sdk` package while the Databricks SDK for Python is in Beta, see the package's [Release history](https://pypi.org/project/databricks-sdk/#history). For example, to install version `0.1.6`:

   ### Venv

   ```bash
   pip3 install databricks-sdk==0.1.6
   ```

   ### Poetry

   ```bash
   poetry add databricks-sdk==0.1.6
   ```

   To upgrade an existing installation of the Databricks SDK for Python package to the latest version, run the following command:

   ### Venv

   ```bash
   pip3 install --upgrade databricks-sdk
   ```

   ### Poetry

   ```bash
   poetry add databricks-sdk@latest
   ```

   To show the Databricks SDK for Python package's current `Version` and other details, run the following command:

   ### Venv

   ```bash
   pip3 show databricks-sdk
   ```

   ### Poetry

   ```bash
   poetry show databricks-sdk
   ```
2. In your Python virtual environment, create a Python code file that imports the Databricks SDK for Python. The following example, in a file named `main.py` with the following contents, simply lists all the clusters in your Azure Databricks workspace:

   ```python
   from databricks.sdk import WorkspaceClient

   w = WorkspaceClient()

   for c in w.clusters.list():
     print(c.cluster_name)
   ```
3. Run your Python code file, assuming a file named `main.py`, by running the `python` command:

   ### Venv

   ```bash
   python3.10 main.py
   ```

   ### Poetry

   If you are in the virtual environment's shell:

   ```bash
   python3.10 main.py
   ```

   If you are not in the virtual environment's shell:

   ```bash
   poetry run python3.10 main.py
   ```

   Note

   By not setting any arguments in the preceding call to `w = WorkspaceClient()`, the Databricks SDK for Python uses its default process for trying to perform Azure Databricks authentication. To override this default behavior, see the following [authentication](#authentication) section.
