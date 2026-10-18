---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ssh_tunnel/05_Run_Python_and_notebooks_in_the_SS"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Databricks using an SSH tunnel - Run Python and notebooks in the SSH session

[← Connect to classic compute](<04_Connect_to_classic_compute.md>) · [Manage dependencies for SSH sessions →](<06_Manage_dependencies_for_SSH_sessio.md>) · section 5/9 of [Connect to Databricks using an SSH tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Connect Visual Studio Code, Cursor, or your terminal to Azure Databricks serverless or classic compute with the SSH tunnel to run Python and notebooks remotely.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ssh-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Select the Python environment provided by your SSH session before running code. For classic compute, this environment includes the built-in Databricks Runtime libraries and [compute-scoped libraries](<../../18_Compute/cluster_libraries.md>).

1. Open the Command Palette (**Cmd/Ctrl+Shift+P**) and select **Python: Select Interpreter**.
2. Select the `pythonEnv-xxx` virtual environment from the list. If you set up Python dependencies using the `--base-environment` flag, select the longer virtual environment name from the list of options. If the virtual environment does not appear:

   1. Run `echo $DATABRICKS_VIRTUAL_ENV` from a terminal within the IDE.

      Example output: `/local_disk0/.ephemeral_nfs/envs/pythonEnv-xxx/bin/python`
   2. Paste the full output as the interpreter path in the **Python: Select Interpreter** prompt.
3. Open a new terminal and the virtual environment should automatically activate.
4. To run a Jupyter notebook, make sure that the virtual environment is selected as the kernel. Click **Select Kernel** in the upper right of the notebook.

Run and debug Python files and `.ipynb` notebooks using the standard Python and Jupyter extensions.

To use Spark in a Python file on serverless compute, initialize a session explicitly:

```python
from databricks.connect import DatabricksSession
spark = DatabricksSession.builder.serverless().profile("DEFAULT").getOrCreate()
```
