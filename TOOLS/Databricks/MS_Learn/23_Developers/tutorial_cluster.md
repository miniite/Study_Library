---
id: "TOOLS/Databricks/MS_Learn/23_Developers/tutorial_cluster"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-cluster"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Run code from PyCharm on classic compute

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-cluster)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to run code on classic compute from PyCharm using Databricks Connect for Python with PyCharm.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-cluster](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/tutorial-cluster); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This article applies to Databricks Connect for Databricks Runtime 13.3 LTS and above.

Databricks Connect enables you to connect popular IDEs such as PyCharm, notebook servers, and other custom applications to Azure Databricks compute. See [Databricks Connect](<databricks_connect_fba110.md>).

This article demonstrates how to quickly get started with Databricks Connect for Python using [PyCharm](https://www.jetbrains.com/help/pycharm/installation-guide.html). You will create a project in PyCharm, install Databricks Connect for Databricks Runtime 13.3 LTS and above, and run simple code on classic compute in your Databricks workspace from PyCharm.

## Requirements

To complete this tutorial, you must meet the following requirements:

- Your workspace, local environment, and compute meet the requirements for Databricks Connect for Python. See [Databricks Connect usage requirements](<requirements.md>).
- You have [PyCharm](https://www.jetbrains.com/help/pycharm/installation-guide.html) installed. This tutorial was tested with PyCharm Community Edition 2023.3.5. If you use a different version or edition of PyCharm, the following instructions might vary.
- If you are using classic compute, you will need the cluster's ID. To get your cluster ID, in your workspace, click **Compute** on the sidebar, and then click your cluster's name. In your web browser's address bar, copy the string of characters between `clusters` and `configuration` in the URL.

## Step 1: Configure Azure Databricks authentication

This tutorial uses Azure Databricks [OAuth user-to-machine (U2M) authentication](<oauth_u2m/_index.md>) and an Azure Databricks [configuration profile](<config_profiles.md>) for authenticating to your Azure Databricks workspace. To use a different authentication type, see [Configure connection properties](<cluster_config/_index.md>).

Configuring OAuth U2M authentication requires the Databricks CLI. For information about installing the Databricks CLI, see [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).

Initiate OAuth U2M authentication, as follows:

1. Use the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) to initiate OAuth token management locally by running the following command for each target workspace.

   In the following command, replace `<workspace-url>` with your Azure Databricks [per-workspace URL](<../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.

   ```bash
   databricks auth login --configure-cluster --host <workspace-url>
   ```

   Tip

   To use serverless compute with Databricks Connect, see [Configure a connection to serverless compute](<cluster_config/_index.md>).
2. The Databricks CLI prompts you to save the information that you entered as an Azure Databricks [configuration profile](<config_profiles.md>). Press `Enter` to accept the suggested profile name, or enter the name of a new or existing profile. Any existing profile with the same name is overwritten with the information that you entered. You can use profiles to quickly switch your authentication context across multiple workspaces.

   To get a list of any existing profiles, in a separate terminal or command prompt, use the Databricks CLI to run the command `databricks auth profiles`. To view a specific profile's existing settings, run the command `databricks auth env --profile <profile-name>`.
3. In your web browser, complete the on-screen instructions to log in to your Azure Databricks workspace.
4. In the list of available clusters that appears in your terminal or command prompt, use your up arrow and down arrow keys to select the target Azure Databricks cluster in your workspace, and then press `Enter`. You can also type any part of the cluster's display name to filter the list of available clusters.
5. To view a profile's current OAuth token value and the token's upcoming expiration timestamp, run one of the following commands:

   - `databricks auth token --host <workspace-url>`
   - `databricks auth token -p <profile-name>`
   - `databricks auth token --host <workspace-url> -p <profile-name>`

   If you have multiple profiles with the same `--host` value, you might need to specify the `--host` and `-p` options together to help the Databricks CLI find the correct matching OAuth token information.

## Step 2: Create the project

1. Start PyCharm.
2. On the main menu, click **File > New Project**.
3. In the **New Project** dialog, click **Pure Python**.
4. For **Location**, click the folder icon, and complete the on-screen directions to specify the path to your new Python project.
5. Leave **Create a main.py welcome script** selected.
6. For **Interpreter type**, click **Project venv**.
7. Expand **Python version**, and use the folder icon or drop-down list to specify the path to the Python interpreter from the preceding requirements.
8. Click **Create**.

![Create the PyCharm project](<../_media/create_project_pycharm_b51167_c93dd8.png>)

## Step 3: Add the Databricks Connect package

1. On PyCharm's main menu, click **View > Tool Windows > Python Packages**.
2. In the search box, enter `databricks-connect`.
3. In the **PyPI repository** list, click **databricks-connect**.
4. In the result pane's **latest** drop-down list, select the version that matches your cluster's Databricks Runtime version. For example, if your cluster has Databricks Runtime 14.3 installed, select **14.3.1**.
5. Click **Install package**.
6. After the package installs, you can close the **Python Packages** window.

![Install the Databricks Connect package](<../_media/install_package_pycharm_aeb8f2_9cf023.png>)

## Step 4: Add code

1. In the **Project** tool window, right-click the project's root folder, and click **New > Python File**.
2. Enter `main.py` and double-click **Python file**.
3. Enter the following code into the file and then save the file, depending on the name of your configuration profile.

   If your configuration profile from Step 1 is named `DEFAULT`, enter the following code into the file, and then save the file:

   ```python
   from databricks.connect import DatabricksSession

   spark = DatabricksSession.builder.getOrCreate()

   df = spark.read.table("samples.nyctaxi.trips")
   df.show(5)
   ```

   If your configuration profile from Step 1 is not named `DEFAULT`, enter the following code into the file instead. Replace the placeholder `<profile-name>` with the name of your configuration profile from Step 1, and then save the file:

   ```python
   from databricks.connect import DatabricksSession

   spark = DatabricksSession.builder.profile("<profile-name>").getOrCreate()

   df = spark.read.table("samples.nyctaxi.trips")
   df.show(5)
   ```

## Step 5: Run the code

1. Start the target cluster in your remote Azure Databricks workspace.
2. After the cluster has started, on the main menu, click **Run > Run 'main'**.
3. In the **Run** tool window (**View > Tool Windows > Run**), in the **Run** tab's **main** pane, the first 5 rows of the `samples.nyctaxi.trips` appear.

## Step 6: Debug the code

1. With the cluster still running, in the preceding code, click the gutter next to `df.show(5)` to set a breakpoint.
2. On the main menu, click **Run > Debug 'main'**.
3. In the **Debug** tool window (**View > Tool Windows > Debug**), in the **Debugger** tab's **Variables** pane, expand the **df** and **spark** variable nodes to browse information about the code's `df` and `spark` variables.
4. In the **Debug** tool window's sidebar, click the green arrow (**Resume Program**) icon.
5. In the **Debugger** tab's **Console** pane, the first 5 rows of the `samples.nyctaxi.trips` appear.

![Debug the PyCharm project](<../_media/debug_project_pycharm_f27aa8_eabb61.png>)
