---
id: "TOOLS/Databricks/MS_Learn/23_Developers/terraform/02_Sample_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Terraform provider - Sample configuration

[← Getting started](<01_Getting_started.md>) · [Testing →](<03_Testing.md>) · section 2/4 of [Databricks Terraform provider](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to manage entire Databricks workspaces along with the rest of cloud infrastructure using a flexible, powerful tool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section provides a sample configuration that you can experiment with to provision an Azure Databricks notebook, a cluster, and a job to run the notebook on the cluster, in an existing Azure Databricks workspace. It assumes that you have already set up the [requirements](#requirements), as well as created a Terraform project and configured the project with Terraform authentication as described in the previous section.

1. Create a file named `me.tf` in your Terraform project, and add the following code. This file gets information about the current user (you):

   ```
   # Retrieve information about the current user.
   data "databricks_current_user" "me" {}
   ```
2. Create another file named `notebook.tf`, and add the following code. This file represents the notebook.

   ```
   variable "notebook_subdirectory" {
     description = "A name for the subdirectory to store the notebook."
     type        = string
     default     = "Terraform"
   }

   variable "notebook_filename" {
     description = "The notebook's filename."
     type        = string
   }

   variable "notebook_language" {
     description = "The language of the notebook."
     type        = string
   }

   resource "databricks_notebook" "this" {
     path     = "${data.databricks_current_user.me.home}/${var.notebook_subdirectory}/${var.notebook_filename}"
     language = var.notebook_language
     source   = "./${var.notebook_filename}"
   }

   output "notebook_url" {
    value = databricks_notebook.this.url
   }
   ```
3. Create another file named `notebook.auto.tfvars`, and add the following code. This file specifies the notebook's properties.

   ```
   notebook_subdirectory = "Terraform"
   notebook_filename     = "notebook-getting-started.py"
   notebook_language     = "PYTHON"
   ```
4. Create another file named `notebook-getting-started.py`, and add the following code. This file represents the notebook's contents.

   ```
   display(spark.range(10))
   ```
5. Create another file named `cluster.tf`, and add the following code. This file represents the cluster.

   ```
   variable "cluster_name" {
     description = "A name for the cluster."
     type        = string
     default     = "My Cluster"
   }

   variable "cluster_autotermination_minutes" {
     description = "How many minutes before automatically terminating due to inactivity."
     type        = number
     default     = 60
   }

   variable "cluster_num_workers" {
     description = "The number of workers."
     type        = number
     default     = 1
   }

   # Create the cluster with the "smallest" amount
   # of resources allowed.
   data "databricks_node_type" "smallest" {
     local_disk = true
   }

   # Use the latest Databricks Runtime
   # Long Term Support (LTS) version.
   data "databricks_spark_version" "latest_lts" {
     long_term_support = true
   }

   resource "databricks_cluster" "this" {
     cluster_name            = var.cluster_name
     node_type_id            = data.databricks_node_type.smallest.id
     spark_version           = data.databricks_spark_version.latest_lts.id
     autotermination_minutes = var.cluster_autotermination_minutes
     num_workers             = var.cluster_num_workers
   }

   output "cluster_url" {
    value = databricks_cluster.this.url
   }
   ```
6. Create another file named `cluster.auto.tfvars`, and add the following code. This file specifies the cluster's properties.

   ```
   cluster_name                    = "My Cluster"
   cluster_autotermination_minutes = 60
   cluster_num_workers             = 1
   ```
7. Create another file named `job.tf`, and add the following code. This file represents the job that runs the notebook on the cluster.

   ```
   variable "job_name" {
     description = "A name for the job."
     type        = string
     default     = "My Job"
   }

   variable "task_key" {
     description = "A name for the task."
     type        = string
     default     = "my_task"
   }

   resource "databricks_job" "this" {
     name = var.job_name
     task {
       task_key = var.task_key
       existing_cluster_id = databricks_cluster.this.cluster_id
       notebook_task {
         notebook_path = databricks_notebook.this.path
       }
     }
     email_notifications {
       on_success = [ data.databricks_current_user.me.user_name ]
       on_failure = [ data.databricks_current_user.me.user_name ]
     }
   }

   output "job_url" {
     value = databricks_job.this.url
   }
   ```
8. Create another file named `job.auto.tfvars`, and add the following code. This file specifies the jobs's properties.

   ```
   job_name = "My Job"
   task_key = "my_task"
   ```
9. Run `terraform plan`. If there are any errors, fix them, and then run the command again.
10. Run `terraform apply`.
11. Verify that the notebook, cluster, and job were created: in the output of the `terraform apply` command, find the URLs for `notebook_url`, `cluster_url`, and `job_url`, and go to them.
12. Run the job: on the **Jobs** page, click **Run now**. After the job finishes, check your email inbox.
13. When you are done with this sample, delete the notebook, cluster, and job from the Azure Databricks workspace by running `terraform destroy`.

    Note

    For more information about the `terraform plan`, `terraform apply`, and `terraform destroy` commands, see [Terraform CLI Documentation](https://developer.hashicorp.com/terraform/cli) in the Terraform documentation.
14. Verify that the notebook, cluster, and job were deleted: refresh the notebook, cluster, and **Jobs** pages to each display a message that the resource cannot be found.
