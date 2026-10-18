---
id: "TOOLS/Databricks/MS_Learn/23_Developers/configure/03_Select_compute_for_running_code_an"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure your Databricks project - Select compute for running code and jobs

[← Change the target deployment workspace](<02_Change_the_target_deployment_works.md>) · [Sync your workspace folder with Databricks →](<04_Sync_your_workspace_folder_with_Da.md>) · section 3/6 of [Configure your Databricks project](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Get information about configuring your project to connect to Databricks using the Databricks IDE extension.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/vscode-ext/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Using the Databricks IDE extension, you can select serverless, select an existing Azure Databricks cluster, or create a new Azure Databricks cluster, for running your code and jobs. Once you have connected to compute, a cluster's ID, Databricks Runtime version, creator, state, and access mode are displayed. You can also start and stop a cluster, and navigate directly to the cluster's page details.

Tip

If you don't want to wait for the jobs cluster to start up, check **Override Jobs cluster in bundle** just below the cluster selection to use the selected cluster for running bundle jobs in development mode. This is not available if you are using serverless compute.

### Use serverless

Serverless compute is managed by Azure Databricks. When you run workloads on serverless compute, Azure Databricks automatically allocates and manages the necessary compute resources.

1. In the **Configuration** view, click **Select compute** or the gear (**Configure compute**) icon.

   ![Configure compute](<../../_media/config_cluster_select_daf5df_0863bd.png>)
2. In the **Command Palette**, select **Serverless**.

   ![Serverless compute selection](<../../_media/serverless_command_1c2d39_9c4f84.png>)

### Use an existing cluster

If you have an existing Azure Databricks cluster that you want to use:

1. In the **Configuration** view, click **Select compute** or the gear (**Configure compute**) icon.
2. In the **Command Palette**, select the cluster that you want to use.

### Create a new cluster

If you do not have an existing Azure Databricks cluster, or you want to create a new one:

1. In the **Configuration** view, click **Select compute** or the gear (**Configure compute**) icon.
2. In the **Command Palette**, click **Create New Cluster**.
3. When prompted to open the external website (your Azure Databricks workspace), click **Open**.
4. If prompted, sign in to your Azure Databricks workspace.
5. Follow the instructions to [create a cluster](<../../18_Compute/configure/_index.md>).

   Note

   Databricks recommends that you create a [Personal Compute](<../../18_Compute/configure/_index.md>) cluster. This enables you to start running workloads immediately, minimizing compute management overhead.
6. After the cluster is created and is running, go back to Visual Studio Code.
7. In the **Configuration** view, next to the cluster, click the gear (**Configure compute**) icon.

   ![Configure cluster icon 3](<../../_media/config_cluster_71ec3c_76b929.png>)

   In the **Command Palette**, click the cluster that you want to use.
