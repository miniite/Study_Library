---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/best_practices/06_Step_5_Create_a_job_to_run_the_not"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Software engineering best practices for Databricks notebooks - Step 5: Create a job to run the notebooks

[← Step 4: Test the shared code](<05_Step_4_Test_the_shared_code.md>) · [(Optional) Step 6: Set up the repo to test the code and run the notebook automatically whenever the code changes →](<07_Optional_Step_6_Set_up_the_repo_to.md>) · section 6/8 of [Software engineering best practices for Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Apply software engineering best practices to Azure Databricks notebooks: version control with Git folders, code sharing, unit testing, and CI/CD.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices](https://learn.microsoft.com/en-us/azure/databricks/notebooks/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In previous steps, you tested your shared code manually and ran your notebooks manually. In this step, you use an Azure Databricks job to test your shared code and run your notebooks automatically, either on-demand or on a regular schedule.

### Step 5.1: Create a job task to run the testing notebook

1. In your workspace, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar.
2. Click **Create**, then **Job**.
3. Edit the name of the job to be `covid_report`.
4. Click the **Notebook** tile to configure the first task. If the **Notebook** tile is not available, click **Add another task type** and search for **Notebook**.
5. For **Task name**, enter `run_notebook_tests`.
6. If necessary, select **Notebook** from the **Type** drop-down menu.
7. For **Source**, select **Git provider**.
8. Click **Add a git reference**.
9. In the **Git information** dialog:
   1. For **Git repository URL**, enter the GitHub [Clone with HTTPS](https://docs.github.com/repositories/creating-and-managing-repositories/cloning-a-repository) URL for your GitHub repo. This article assumes that your URL ends with `best-notebooks.git`, for example `https://github.com/<your-GitHub-username>/best-notebooks.git`.
   2. For **Git provider**, select **GitHub**.
   3. For **Git reference (branch / tag / commit)**, enter `main`.
   4. Next to **Git reference (branch / tag / commit)**, select **branch**.
   5. Click **Confirm**.
10. For **Path**, enter `notebooks/run_unit_tests`. Do not add the `.py` file extension.
11. For **Cluster**, select the cluster from the previous step.
12. Click **Create task**.

Note

In this scenario, Databricks does not recommend that you use the schedule button in the notebook as described in [Create and manage scheduled notebook jobs](<../schedule_notebook_jobs.md>) to schedule a job to run this notebook periodically. This is because the schedule button creates a job by using the latest *working* copy of the notebook in the workspace repo. Instead, Databricks recommends that you follow the preceding instructions to create a job that uses the latest *committed* version of the notebook in the repo.

### Step 5.2: Create a job task to run the main notebook

1. Click the **+ Add task** icon.
2. A pop-up menu appears. Select **Notebook**.
3. For **Task name**, enter `run_main_notebook`.
4. For **Type**, select **Notebook**.
5. For **Path**, enter `notebooks/covid_eda_modular`. Do not add the `.py` file extension.
6. For **Cluster**, select the cluster from the previous step.
7. Verify **Depends on** value is `run_notebook-tests`.
8. Click **Create task**.

### Step 5.3 Run the job

1. Click **Run now**.
2. In the pop-up, click **View run**.
3. To see the job results, click on the **run\_notebook\_tests** tile, the **run\_main\_notebook** tile, or both. The results on each tile are the same as if you ran the notebooks yourself, one by one.

Note

This job ran on-demand. To set up this job to run on a regular basis, see [Automate jobs with schedules and triggers](<../../07_Data_Engineering/triggers.md>).
