---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ssh_tunnel/07_SSH_tunnel_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Databricks using an SSH tunnel - SSH tunnel limitations

[← Manage dependencies for SSH sessions](<06_Manage_dependencies_for_SSH_sessio.md>) · [Troubleshoot SSH tunnel connections →](<08_Troubleshoot_SSH_tunnel_connection.md>) · section 7/9 of [Connect to Databricks using an SSH tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Connect Visual Studio Code, Cursor, or your terminal to Azure Databricks serverless or classic compute with the SSH tunnel to run Python and notebooks remotely.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The SSH tunnel provided by Databricks has the following limitations:

- Shared clusters are not supported.
- The Databricks IDE extension and the SSH tunnel are not yet compatible and should not be used together.
- Files edited outside `/Workspace`, `/Volumes`, and `/dbfs` are lost on cluster restart.
- A maximum of 10 SSH connections are allowed per cluster.
- Inactive sessions might drop after 1 hour.
- The SSH tunnel cannot be launched from other remote environments or Docker containers.
- You might encounter performance or connection issues when three or more Jupyter notebooks are open simultaneously.

### Notebook behavior in SSH sessions

There are some differences in notebooks when using the SSH tunnel:

- Python files don’t define any Databricks globals (like `spark` or `dbutils`). You must import them explicitly with `from databricks.sdk.runtime import spark`.
- For ipynb notebooks, these features are available:
  - Databricks globals: `display`, `displayHTML`, `dbutils`, `table`, `sql`, `udf`, `getArgument`, `sc`, `sqlContext`, `spark`
  - `%sql` magic command to execute SQL cells

To work with Python source “notebooks”:

- Search for `jupyter.interactiveWindow.cellMarker.codeRegex` and set it to:

  ```
  ^# COMMAND ----------|^# Databricks notebook source|^(#\\s*%%|#\\s*\\<codecell\\>|#\\s*In\\[\\d*?\\]|#\\s*In\\[ \\])
  ```
- Search for `jupyter.interactiveWindow.cellMarker.default` and set it to:

  ```
  # COMMAND ----------
  ```
