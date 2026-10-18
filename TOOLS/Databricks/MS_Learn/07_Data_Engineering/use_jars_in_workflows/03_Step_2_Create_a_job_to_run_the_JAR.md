---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_jars_in_workflows/03_Step_2_Create_a_job_to_run_the_JAR"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and run JARs on serverless compute - Step 2: Create a job to run the JAR

[← Step 1: Build a JAR](<02_Step_1_Build_a_JAR.md>) · [Troubleshooting →](<04_Troubleshooting.md>) · section 3/4 of [Create and run JARs on serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Package Java or Scala code in a JAR and run it as a JAR task on serverless compute in a Lakeflow Job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-jars-in-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In your workspace, click ![Workflows icon.](<../../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar.
2. Click **Create**, then **Job**.
3. Click the **JAR** tile to configure the first task. If the **JAR** tile is not available, click **Add another task type** and search for **JAR**.
4. Optionally, replace the name of the job, which defaults to **`New Job <date-time>`**, with your job name.
5. In **Task name**, enter a name for the task, for example `JAR_example`.
6. If necessary, select **JAR** from the **Type** drop-down menu.
7. For **Main class**, enter the package and class of your JAR. If you followed the example earlier, enter `com.examples.SparkJar`.
8. For **Compute**, select **Serverless**.
9. Configure the serverless environment:

   1. Select an environment, then click ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) **Edit** to configure it.
   2. Select **4** or higher for the **Environment version**.
   3. Add your JAR file by dragging and dropping it into the file selector, or browse to select it from a Unity Catalog volume or workspace location.
10. For **Parameters**, for this example, enter `["Hello", "World!"]`.
11. Click **Save task**.

## Step 3: Run the job and view the job run details

Click ![Run Now Button](<../../_media/run_now_button_175dbb_5eeac8.png>) to run the workflow. To view [details for the run](<../monitor/_index.md>), click **View run** in the **Triggered run** pop-up or click the link in the **Start time** column for the run in the [job runs](<../monitor/_index.md>) view.

When the run completes, the output appears in the **Output** pane, including the arguments you passed to the task.
