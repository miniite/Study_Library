---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/best_practices/02_Step_1_Set_up_Databricks_Git_folde"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Software engineering best practices for Databricks notebooks - Step 1: Set up Databricks Git folders

[← Requirements](<01_Requirements.md>) · [Step 2: Import and run the notebook →](<03_Step_2_Import_and_run_the_notebook.md>) · section 2/8 of [Software engineering best practices for Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Apply software engineering best practices to Azure Databricks notebooks: version control with Git folders, code sharing, unit testing, and CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices](https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you connect your existing GitHub repo to Azure Databricks Git folders in your existing Azure Databricks workspace.

To enable your workspace to connect to your GitHub repo, you must first provide your workspace with your GitHub credentials, if you have not done so already.

### Step 1.1: Provide your GitHub credentials

1. Click your username at the top right of the workspace, and then click **Settings** in the drop-down list.
2. In the **Settings** sidebar, under **User**, click **Linked accounts**.
3. Under **Git integration**, for **Git provider**, select **GitHub**.
4. Click **Personal access token**.
5. For **Git provider username or email**, enter your GitHub username.
6. For **Token**, enter your [GitHub personal access token (classic)](https://docs.github.com/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token). This personal access token (classic) must have the **repo** and **workflow** permissions.
7. Click **Save**.

### Step 1.2: Connect to your GitHub repo

1. On the workspace sidebar, click **Workspace**.
2. In the **Workspace** browser, expand **Workspace > Users**.
3. Right-click your username folder, and then click **Create > Git folder**.
4. In the **Create Git folder** dialog:
   1. For **Git repository URL**, enter the GitHub [Clone with HTTPS](https://docs.github.com/repositories/creating-and-managing-repositories/cloning-a-repository) URL for your GitHub repo. This article assumes that your URL ends with `best-notebooks.git`, for example `https://github.com/<your-GitHub-username>/best-notebooks.git`.
   2. For **Git provider**, select **GitHub**.
   3. Leave **Git folder name** set to the name of your repo, for example `best-notebooks`.
   4. Click **Create Git folder**.
