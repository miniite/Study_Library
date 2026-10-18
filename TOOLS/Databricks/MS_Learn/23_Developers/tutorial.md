---
id: "TOOLS/Databricks/MS_Learn/23_Developers/tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Run Python on a cluster and as a job using the Databricks IDE extension

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Databricks extension for Visual Studio Code to run your local Python code on a remote Azure Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial walks you through setting up the Databricks IDE extension, and then running Python on an Azure Databricks cluster and as an Azure Databricks job in your remote workspace. See [Databricks IDE extension](<vscode_ext.md>).

## Requirements

This tutorial requires that:

- You have installed the Databricks IDE extension. See [Install the Databricks IDE extension](<install.md>).
- You have a remote Azure Databricks cluster to use. Make a note of the cluster's name. To view your available clusters, in your Azure Databricks workspace sidebar, click **Compute**. See [Compute](<../18_Compute/compute.md>).

## Step 1: Create a new Databricks project

In this step, you create a new Databricks project and configure the connection with your remote Azure Databricks workspace.

1. Launch Visual Studio Code, then click **File > Open Folder** and open some empty folder on your local development machine.
2. On the sidebar, click the **Databricks** logo icon. This opens the Databricks extension.
3. In the **Configuration** view, click **Create configuration**.
4. The **Command Palette** to configure your Databricks workspace opens. For **Databricks Host**, enter or select your [per-workspace URL](<../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.
5. Select an authentication profile for the project. See [Set up authorization for the Databricks IDE extension](<authentication.md>).

## Step 2: Add cluster information to the Databricks extension and start the cluster

1. With the **Configuration** view already open, click **Select a cluster** or click the gear (**Configure cluster**) icon.

   ![Configure cluster](<../_media/config_cluster_71ec3c_76b929.png>)
2. In the **Command Palette**, select the name of the cluster that you created previously.
3. Click the play icon (**Start Cluster**) if it is not already started.

## Step 3: Create and run Python code

1. Create a local Python code file: on the sidebar, click the folder (**Explorer**) icon.
2. On the main menu, click **File > New File** and choose a Python file. Name the file **demo.py** and save it to the project's root.
3. Add the following code to the file and then save it. This code creates and displays the contents of a basic PySpark DataFrame:

   ```python
   from pyspark.sql import SparkSession
   from pyspark.sql.types import *

   spark = SparkSession.builder.getOrCreate()

   schema = StructType([
      StructField('CustomerID', IntegerType(), False),
      StructField('FirstName',  StringType(),  False),
      StructField('LastName',   StringType(),  False)
   ])

   data = [
      [ 1000, 'Mathijs', 'Oosterhout-Rijntjes' ],
      [ 1001, 'Joost',   'van Brunswijk' ],
      [ 1002, 'Stan',    'Bokenkamp' ]
   ]

   customers = spark.createDataFrame(data, schema)
   customers.show()
   ```

   ```output
   # +----------+---------+-------------------+
   # |CustomerID|FirstName|           LastName|
   # +----------+---------+-------------------+
   # |      1000|  Mathijs|Oosterhout-Rijntjes|
   # |      1001|    Joost|      van Brunswijk|
   # |      1002|     Stan|          Bokenkamp|
   # +----------+---------+-------------------+
   ```
4. Click the **Run on Databricks** icon next to the list of editor tabs, and then click **Upload and Run File**. The output appears in the **Debug Console** view.

   ![Upload and run file from icon](<../_media/upload_and_run_file_icon_64f4b1_c1a857.png>)

   Alternatively, in the **Explorer** view, right-click the `demo.py` file, and then click **Run on Databricks** > **Upload and Run File**.

   ![Upload and run file from context menu](<../_media/upload_and_run_file_context_c07fc5_b6978d.png>)

## Step 4: Run the code as a job

To run `demo.py` as a job, click the **Run on Databricks** icon next to the list of editor tabs, and then click **Run File as Workflow**. The output appears in a separate editor tab next to the `demo.py` file editor.

![Run file as workflow from icon](<../_media/run_file_as_workflow_icon_4396fc_a4e0c5.png>)

Alternatively, right-click the `demo.py` file in the **Explorer** panel, then select **Run on Databricks** > **Run File as Workflow**.

![Run file as workflow from context menu](<../_media/run_file_as_workflow_context_93863c_84e61d.png>)

## Next steps

Now that you have successfully used the Databricks IDE extension to upload a local Python file and run it remotely, you can also:

- Explore Declarative Automation Bundles resources and variables using the extension UI. See [Bundle and explorer features](<bundles.md>).
- Run or debug Python code with Databricks Connect. See [Debug code using Databricks Connect for the Databricks IDE extension](<databricks_connect.md>).
- Run a file or a notebook as an Azure Databricks job. See [Run a file on a cluster or a file or notebook as a job in Azure Databricks using the Databricks IDE extension](<run.md>).
- Run tests with `pytest`. See [Run Python tests using the Databricks IDE extension](<pytest.md>).
