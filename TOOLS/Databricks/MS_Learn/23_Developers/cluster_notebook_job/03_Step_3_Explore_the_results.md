---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cluster_notebook_job/03_Step_3_Explore_the_results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cluster-notebook-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create clusters, notebooks, and jobs with Terraform - Step 3: Explore the results

[← Step 2: Run the configurations](<02_Step_2_Run_the_configurations.md>) · [overview ↑](<_index.md>) · section 3/3 of [Create clusters, notebooks, and jobs with Terraform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to use the Databricks Terraform provider to create a cluster, a notebook, and a job in an existing Azure Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cluster-notebook-job](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cluster-notebook-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. If you created a cluster, in the output of the `terraform apply` command, copy the link next to `cluster_url`, and paste it into your web browser's address bar.
2. If you created a notebook, in the output of the `terraform apply` command, copy the link next to `notebook_url`, and paste it into your web browser's address bar.

   Note

   Before you use the notebook, you might need to customize its contents. See the related documentation about how to customize the notebook.
3. If you created a job, in the output of the `terraform apply` command, copy the link next to `job_url`, and paste it into your web browser's address bar.

   Note

   Before you run the notebook, you might need to customize its contents. See the links at the beginning of this article for related documentation about how to customize the notebook.
4. If you created a job, run the job as follows:

   1. Click **Run now** on the job page.
   2. After the job finishes running, to view the job run's results, in the **Completed runs (past 60 days)** list on the job page, click the most recent time entry in the **Start time** column. The **Output** pane shows the result of running the notebook's code.

## Step 4: Clean up

In this step, you delete the preceding resources from your workspace.

1. Check to see what Terraform will do in your workspace, before Terraform actually does it, by running the `terraform plan` command.

   ```bash
   terraform plan
   ```
2. Delete the cluster, the notebook, and the job from your workspace by running the `terraform destroy` command. When prompted to delete, type `yes` and press **Enter**.

   ```bash
   terraform destroy
   ```

   Terraform deletes the resources that are specified in your project.
