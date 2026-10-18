---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sdk_python/05_Use_Databricks_Utilities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SDK for Python - Use Databricks Utilities

[← Use the Databricks SDK for Python from an Azure Databricks notebook](<04_Use_the_Databricks_SDK_for_Python.md>) · [Code examples →](<06_Code_examples.md>) · section 5/8 of [Databricks SDK for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to use the Databricks SDK for Python to automate Databricks operations using Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sdk-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use [Databricks Utilities](<../databricks_utils/_index.md>) from Databricks SDK for Python code running on your local development machine or from within an Azure Databricks notebook.

- From your local development machine, Databricks Utilities has access only to the `dbutils.fs`, `dbutils.secrets`, `dbutils.widgets`, and `dbutils.jobs` command groups.
- From an Azure Databricks notebook that is attached to an Azure Databricks cluster, Databricks Utilities has access to all of the available Databricks Utilities command groups, but the `dbutils.notebook` command group is limited to two levels of commands only, for example `dbutils.notebook.run` or `dbutils.notebook.exit`.

To call Databricks Utilities from either your local development machine or an Azure Databricks notebook, use `dbutils` within `WorkspaceClient`. This code example uses default Azure Databricks notebook authentication to call `dbutils` within `WorkspaceClient` to list the paths of all of the objects in the DBFS root of the workspace.

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
d = w.dbutils.fs.ls('/')

for f in d:
  print(f.path)
```

Alternatively, you can call `dbutils` directly. However, you are limited to using default Azure Databricks notebook authentication only. This code example calls `dbutils` directly to list all of the objects in the DBFS root of the workspace.

```python
from databricks.sdk.runtime import *

d = dbutils.fs.ls('/')

for f in d:
  print(f.path)
```

To access Unity Catalog [volumes](<../../06_Data_guides/volumes/_index.md>), use `files` within `WorkspaceClient`. See [Manage files in Unity Catalog volumes](#files-in-volumes). You cannot use `dbutils` by itself or within `WorkspaceClient` to access volumes.

See also [Interaction with dbutils](https://github.com/databricks/databricks-sdk-py#interaction-with-dbutils).
