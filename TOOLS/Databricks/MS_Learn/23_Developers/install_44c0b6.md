---
id: "TOOLS/Databricks/MS_Learn/23_Developers/install_44c0b6"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/install"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Install Databricks Connect for Python

**Learn page** · `install-set-up-deploy` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/install)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to install Databricks Connect for Python. Databricks Connect allows you to connect popular IDEs and other custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/install](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/install); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article covers Databricks Connect for Databricks Runtime 13.3 LTS and above.

This article describes how to install Databricks Connect for Python. See [Databricks Connect](<databricks_connect_fba110.md>).

## Requirements

Before installing Databricks Connect, make sure your workspace and local environment meet the requirements. See [Databricks Connect usage requirements](<requirements.md>).

## Activate a Python virtual environment

Databricks strongly recommends that you have a Python *virtual environment* activated for each Python version that you use with Databricks Connect. Python virtual environments help to make sure that you are using the correct versions of Python and Databricks Connect together. For more information about these tools and how to activate them, see [venv](https://docs.python.org/3/library/venv.html) or [Poetry](https://python-poetry.org/docs/managing-environments/).

## Install the Databricks Connect client

This section describes how to install the [Databricks Connect client](https://pypi.org/project/databricks-connect/) with [venv](https://docs.python.org/3/library/venv.html) or [Poetry](https://python-poetry.org/).

Note

If you already have the Databricks IDE extension installed, you can install Databricks Connect for Databricks Runtime 13.3 LTS and above using the extension. See [Debug code using Databricks Connect for the Databricks IDE extension](<databricks_connect.md>).

### Install the Databricks Connect client with venv

1. With your virtual environment activated, uninstall PySpark, if it is already installed, by running the `uninstall` command. This is required because the `databricks-connect` package conflicts with PySpark. For details, see [Conflicting PySpark installations](<troubleshooting_8ea652.md#conflicting-pyspark-installations>). To check whether PySpark is already installed, run the `show` command.

   ```bash
   # Is PySpark already installed?
   pip3 show pyspark

   # Uninstall PySpark
   pip3 uninstall pyspark
   ```
2. With your virtual environment still activated, install the Databricks Connect client by running the `install` command. Use the `--upgrade` option to upgrade any existing client installation to the specified version.

   ```bash
   pip3 install --upgrade "databricks-connect==17.3.*"  # Or X.Y.* to match your cluster version.
   ```

   Note

   Databricks recommends that you append the “dot-asterisk” notation to specify `databricks-connect==X.Y.*` instead of `databricks-connect=X.Y`, to make sure that the most recent package is installed. While this is not a requirement, it helps make sure that you can use the latest supported features for that cluster.

### Install the Databricks Connect client with Poetry

1. With your virtual environment activated, uninstall PySpark, if it is already installed, by running the `remove` command. This is required because the `databricks-connect` package conflicts with PySpark. For details, see [Conflicting PySpark installations](<troubleshooting_8ea652.md#conflicting-pyspark-installations>). To check whether PySpark is already installed, run the `show` command.

   ```bash
   # Is PySpark already installed?
   poetry show pyspark

   # Uninstall PySpark
   poetry remove pyspark
   ```
2. With your virtual environment still activated, install the Databricks Connect client by running the `add` command.

   ```bash
   poetry add databricks-connect@~17.3  # Or X.Y to match your cluster version.
   ```

   Note

   Databricks recommends that you use the “at-tilde” notation to specify `databricks-connect@~17.3` instead of `databricks-connect==17.3`, to make sure that the most recent package is installed. While this is not a requirement, it helps make sure that you can use the latest supported features for that cluster.
