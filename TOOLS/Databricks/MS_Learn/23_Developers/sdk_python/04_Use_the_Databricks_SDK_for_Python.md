---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_python/04_Use_the_Databricks_SDK_for_Python"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Python - Use the Databricks SDK for Python from an Azure Databricks notebook

[← Authenticate the Databricks SDK for Python with your Azure Databricks account or workspace](<03_Authenticate_the_Databricks_SDK_fo.md>) · [Use Databricks Utilities →](<05_Use_Databricks_Utilities.md>) · section 4/8 of [Databricks SDK for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to use the Databricks SDK for Python to automate Databricks operations using Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can call Databricks SDK for Python functionality from an Azure Databricks notebook that has an attached Azure Databricks cluster with the Databricks SDK for Python installed. It is installed by default on all Azure Databricks clusters that use Databricks Runtime 13.3 LTS or above. For Azure Databricks clusters that use Databricks Runtime 12.2 LTS and below, you must install the Databricks SDK for Python first. See [Step 1: Install or upgrade the Databricks SDK for Python](#install-sdk-cluster).

To see the Databricks SDK for Python version that is installed for a specific Databricks Runtime version, see the *Installed Python libraries* section of the [Databricks Runtime release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) for that version.

Databricks recommends that you install the latest available version of the SDK from [PiPy](https://pypi.org/project/databricks-sdk/), but at a minimum install or upgrade to Databricks SDK for Python 0.6.0 or above, as default Azure Databricks notebook authentication is used by version 0.6.0 and above on all Databricks Runtime versions.

Note

Databricks Runtime 15.1 is the first Databricks Runtime to have a version of the Databricks SDK for Python (0.20.0) installed that supports default notebook authentication with no upgrade required.

The following table outlines notebook authentication support for Databricks SDK for Python and Databricks Runtime versions:

| SDK/Databricks Runtime | 10.4 LTS | 11.3 LTS | 12.3 LTS | 13.3 LTS | 14.3 LTS | 15.1 and above |
| --- | --- | --- | --- | --- | --- | --- |
| **0.1.7 and below** |  |  |  |  |  |  |
| **0.1.10** |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| **0.6.0** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| **0.20.0 and above** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

Default Azure Databricks notebook authentication relies on a temporary Azure Databricks personal access token that Azure Databricks automatically generates in the background for its own use. Azure Databricks deletes this temporary token after the notebook stops running.

Important

- Default Azure Databricks notebook authentication works only on the cluster's driver node and not on any of the cluster's worker or executor nodes.
- Azure Databricks notebook authentication does not work with Azure Databricks configuration profiles.
- Azure Databricks notebook authentication does not work with [Databricks Container Services](<../../18_Compute/custom_containers/01_Requirements.md#limitations>).

If you want to call Azure Databricks [account-level](https://docs.databricks.com/api/account) APIs or if you want to use a Databricks authentication type other than default Databricks notebook authentication, the following authentication types are also supported:

| Authentication type | Databricks SDK for Python versions |
| --- | --- |
| [OAuth machine-to-machine (M2M) authentication](<../oauth_m2m/_index.md>) | 0.18.0 and above |
| [OAuth user-to-machine (U2M) authentication](<../oauth_u2m/_index.md>) | 0.19.0 and above |
| [Microsoft Entra ID service principal authentication](<../azure_sp/_index.md>) | All versions |
| [Azure CLI authentication](<../azure_cli/_index.md>) | All versions |
| [Databricks personal access token authentication](<../pat/_index.md>) | All versions |

[Azure managed identities authentication](<../azure_mi/_index.md>) is not yet supported.

### Step 1: Install or upgrade the Databricks SDK for Python

Note

Databricks SDK for Python is installed by default on all Azure Databricks clusters that use Databricks Runtime 13.3 LTS or above.

1. Azure Databricks Python notebooks can use the Databricks SDK for Python just like any other Python library. To install or upgrade the Databricks SDK for Python library on the attached Azure Databricks cluster, run the `%pip` magic command from a notebook cell as follows:

   ```python
   %pip install databricks-sdk --upgrade
   ```
2. After you run the `%pip` magic command, you must restart Python to make the installed or upgraded library available to the notebook. To do this, run the following command from a notebook cell immediately after the cell with the `%pip` magic command:

   ```python
   dbutils.library.restartPython()
   ```
3. To display the installed version of the Databricks SDK for Python, run the following command from a notebook cell:

   ```python
   %pip show databricks-sdk | grep -oP '(?<=Version: )\S+'
   ```

### Step 2: Run your code

In your notebook cells, create Python code that imports and then calls the Databricks SDK for Python. The following example uses default Azure Databricks notebook authentication to list all the clusters in your Azure Databricks workspace:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

for c in w.clusters.list():
  print(c.cluster_name)
```

When you run this cell, a list of the names of all of the available clusters in your Azure Databricks workspace appears.

To use a different Azure Databricks authentication type, see [Authorization methods](<../auth.md#auth-types>) and click the corresponding link for additional technical details.
