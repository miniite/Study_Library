---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_connect_legacy/06_Use_Databricks_Connect_Classic_Jup"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Connect for Databricks Runtime 12.2 LTS and below - Use Databricks Connect - Classic Jupyter Notebook

[← Use Databricks Connect - JupyterLab](<05_Use_Databricks_Connect_JupyterLab.md>) · [Use Databricks Connect - PyCharm →](<07_Use_Databricks_Connect_PyCharm.md>) · section 6/20 of [Databricks Connect for Databricks Runtime 12.2 LTS and below](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/20)** - Learn how to use Databricks Connect to connect your favorite IDE, notebook server, or custom applications to Azure Databricks clusters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Before you begin to use Databricks Connect, you must [meet the requirements](#requirements-legacy) and [set up the client](#set-up-legacy) for Databricks Connect.

The configuration script for Databricks Connect automatically adds the package to your project configuration. To get started in a Python kernel, run:

```python
from pyspark.sql import SparkSession
spark = SparkSession.builder.getOrCreate()
```

To enable the `%sql` shorthand for running and visualizing SQL queries, use the following snippet:

```python
from IPython.core.magic import line_magic, line_cell_magic, Magics, magics_class

@magics_class
class DatabricksConnectMagics(Magics):

   @line_cell_magic
   def sql(self, line, cell=None):
       if cell and line:
           raise ValueError("Line must be empty for cell magic", line)
       try:
           from autovizwidget.widget.utils import display_dataframe
       except ImportError:
           print("Please run `pip install autovizwidget` to enable the visualization widget.")
           display_dataframe = lambda x: x
       return display_dataframe(self.get_spark().sql(cell or line).toPandas())

   def get_spark(self):
       user_ns = get_ipython().user_ns
       if "spark" in user_ns:
           return user_ns["spark"]
       else:
           from pyspark.sql import SparkSession
           user_ns["spark"] = SparkSession.builder.getOrCreate()
           return user_ns["spark"]

ip = get_ipython()
ip.register_magics(DatabricksConnectMagics)
```

#### Visual Studio Code

Note

Before you begin to use Databricks Connect, you must [meet the requirements](#requirements-legacy) and [set up the client](#set-up-legacy) for Databricks Connect.

To use Databricks Connect with Visual Studio Code, do the following:

1. Verify that the [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) is installed.
2. Open the Command Palette (**Command+Shift+P** on macOS and **Ctrl+Shift+P** on Windows/Linux).
3. Select a Python interpreter. Go to **Code > Preferences > Settings**, and choose **python settings**.
4. Run `databricks-connect get-jar-dir`.
5. Add the directory returned from the command to the User Settings JSON under `python.venvPath`. This should be added to the Python Configuration.
6. Disable the linter. Click the **…** on the right side and **edit json settings**. The modified settings are as follows:

   ![VS Code configuration](<../../_media/vscode_1b9c9d_188620.png>)
7. If running with a virtual environment, which is the recommended way to develop for Python in VS Code, in the Command Palette type `select python interpreter` and point to your environment that *matches* your cluster Python version.

   ![Select Python interpreter](<../../_media/select_intepreter_d1ba46_30f996.png>)

   For example, if your cluster is Python 3.9, your development environment should be Python 3.9.

   ![Python version](<../../_media/python35_5fdf7b_85c4c6.png>)
