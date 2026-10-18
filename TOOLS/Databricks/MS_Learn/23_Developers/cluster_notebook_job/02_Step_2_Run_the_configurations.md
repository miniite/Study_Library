---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cluster_notebook_job/02_Step_2_Run_the_configurations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cluster-notebook-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create clusters, notebooks, and jobs with Terraform - Step 2: Run the configurations

[← Step 1: Create and configure the Terraform project](<01_Step_1_Create_and_configure_the_Te.md>) · [Step 3: Explore the results →](<03_Step_3_Explore_the_results.md>) · section 2/3 of [Create clusters, notebooks, and jobs with Terraform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to use the Databricks Terraform provider to create a cluster, a notebook, and a job in an existing Azure Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cluster-notebook-job](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cluster-notebook-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you run the Terraform configurations to deploy the cluster, the notebook, and the job into your Azure Databricks workspace.

1. Check to see whether your Terraform configurations are valid by running the `terraform validate` command. If any errors are reported, fix them, and run the command again.

   ```bash
   terraform validate
   ```
2. Check to see what Terraform will do in your workspace, before Terraform actually does it, by running the `terraform plan` command.

   ```bash
   terraform plan
   ```
3. Deploy the cluster, the notebook, and the job into your workspace by running the `terraform apply` command. When prompted to deploy, type `yes` and press **Enter**.

   ```bash
   terraform apply
   ```

   Terraform deploys the resources that are specified in your project. Deploying these resources (especially a cluster) can take several minutes.
