---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/best_practices/03_Step_2_Import_and_run_the_notebook"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Software engineering best practices for Databricks notebooks - Step 2: Import and run the notebook

[← Step 1: Set up Databricks Git folders](<02_Step_1_Set_up_Databricks_Git_folde.md>) · [Step 3: Move code into a shared module →](<04_Step_3_Move_code_into_a_shared_mod.md>) · section 3/8 of [Software engineering best practices for Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Apply software engineering best practices to Azure Databricks notebooks: version control with Git folders, code sharing, unit testing, and CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices](https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you import an existing external notebook into your repo. You could create your own notebooks for this walkthrough, but to speed things up we provide them for you here.

### Step 2.1: Create a working branch in the repo

In this substep, you create a branch named `eda` in your repo. This branch enables you to work on files and code independently from your repo's `main` branch, which is a software engineering best practice. (You can give your branch a different name.)

Note

In some repos, the `main` branch may be named `master` instead. If so, replace `main` with `master` throughout this walkthrough.

Tip

If you're not familiar with working in Git branches, see [Git Branches - Branches in a Nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell) on the Git website.

1. The Git folder from Step 1.2 should be open. If not, then in the **Workspace** sidebar, expand **Workspace > Users**, then expand your username folder, and click your Git folder.
2. Next to the folder name under the workspace navigation breadcrumb, click the **main** Git branch button.
3. In the **best-notebooks** dialog, click the **Create branch** button.

   Note

   If your repo has a name other than `best-notebooks`, this dialog's title will be different, here and throughout this walkthrough.
4. Enter `eda`, and click **Create**.
5. Close this dialog.

### Step 2.2: Import the notebook into the repo

In this substep, you import an existing notebook from another repo into your repo. This notebook does the following:

- Copies a CSV file from the [owid/covid-19-data](https://github.com/owid/covid-19-data) GitHub repository onto a cluster in your workspace. This CSV file contains public data about COVID-19 hospitalizations and intensive care metrics from around the world.
- Reads the CSV file's contents into a [pandas](https://pandas.pydata.org/) [DataFrame](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html).
- Filters the data to contain metrics from only the United States.
- Displays a plot of the data.
- Saves the pandas DataFrame as a [Pandas API on Spark](https://spark.apache.org/docs/latest/api/python/tutorial/pandas_on_spark/index.html) [DataFrame](https://spark.apache.org/docs/latest/api/python/reference/pyspark.pandas/frame.html).
- Performs data cleansing on the Pandas API on Spark DataFrame.
- Writes the Pandas API on Spark DataFrame as a [Delta table](<../../21_Tables/tutorial/_index.md>) in your workspace.
- Displays the Delta table's contents.

While you could create your own notebook in your repo here, importing an existing notebook instead helps to speed up this walkthrough. To create a notebook in this branch or move an existing notebook into this branch instead of importing a notebook, see [Workspace files basic usage](<../../06_Data_guides/workspace_basics.md>).

1. From the **best-notebooks** Git folder, click **Create > Folder**.
2. In the **New folder** dialog, enter `notebooks`, and then click **Create**.
3. From the **notebooks** folder, click the kebab, then **Import**.
4. In the **Import** dialog:
   1. For **Import from**, select **URL**.
   2. Enter the URL to the raw contents of the `covid_eda_raw` notebook in the `databricks/notebook-best-practices` repo in GitHub. To get this URL:
      i. Go to <https://github.com/databricks/notebook-best-practices>.
      ii. Click the `notebooks` folder.
      iii. Click the `covid_eda_raw.py` file.
      iv. Click **Raw**.
      v. Copy the full URL from your web browser's address bar over into the **Import** dialog.

      Note

      The **Import** dialog works with Git URLs for public repositories only.
   3. Click **Import**.

### Step 2.3: Run the notebook

1. If the notebook is not already showing, open the **notebooks** folder, and then click the **covid\_eda\_raw** notebook inside of the folder.
2. [Select the cluster to attach this notebook to](<../notebook_compute.md#attach>). For instructions on creating a cluster, see [Create a cluster](<../../18_Compute/configure/_index.md>).
3. Click **Run All**.
4. Wait while the notebook runs.

After the notebook finishes running, in the notebook you should see a plot of the data as well as over 600 rows of raw data in the Delta table. If the cluster was not already running when you started running this notebook, it could take several minutes for the cluster to start up before displaying the results.

### Step 2.4: Check in and merge the notebook

In this substep, you save your work so far to your GitHub repo. You then merge the notebook from your working branch into your repo's `main` branch.

1. Next to the notebook's name, click the **eda** Git branch button.
2. In the **best-notebooks** dialog, on the **Changes** tab, make sure the **notebooks/covid\_eda\_raw.py** file is selected.
3. For **Commit message (required)**, enter `Added raw notebook`.
4. For **Description (optional)**, enter `This is the first version of the notebook.`
5. Click **Commit & Push**.
6. Click the pull request link in **Create a pull request on your git provider** in the banner.
7. In GitHub, create the pull request, and then merge the pull request into the `main` branch.
8. Back in your Azure Databricks workspace, close the **best-notebooks** dialog if it is still showing.
