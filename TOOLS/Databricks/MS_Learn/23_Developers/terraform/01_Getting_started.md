---
id: "TOOLS/Databricks/MS_Learn/23_Developers/terraform/01_Getting_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Terraform provider - Getting started

[← overview](<_index.md>) · [Sample configuration →](<02_Sample_configuration.md>) · section 1/4 of [Databricks Terraform provider](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to manage entire Databricks workspaces along with the rest of cloud infrastructure using a flexible, powerful tool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you install and configure requirements to use Terraform and the Databricks Terraform provider on your local development machine. You then configure Terraform authentication. Following this section, this article provides a [sample configuration](#sample-configuration) that you can experiment with to provision an Azure Databricks notebook, cluster, and a job to run the notebook on the cluster in an existing Azure Databricks workspace.

### Requirements

1. You must have the Terraform CLI. See [Download Terraform](https://www.terraform.io/downloads.html) on the Terraform website.
2. You must have a Terraform project. In your terminal, create an empty directory and then switch to it. (Each separate set of Terraform configuration files must be in its own directory, which is called a Terraform *project*.) For example: `mkdir terraform_demo && cd terraform_demo`.

   ```bash
   mkdir terraform_demo && cd terraform_demo
   ```

   Include Terraform configurations for your project in one or more configuration files in your Terraform project. For information about the configuration file syntax, see [Terraform Language Documentation](https://developer.hashicorp.com/terraform/language) on the Terraform website.
3. You must add to your Terraform project a dependency for the Databricks Terraform provider. Add the following to one of the configuration files in your Terraform project:

   ```
   terraform {
     required_providers {
       databricks = {
         source = "databricks/databricks"
       }
     }
   }
   ```
4. You must configure authentication for your Terraform project. See [Authentication](https://registry.terraform.io/providers/databrickslabs/databricks/latest/docs#authentication) in the Databricks Terraform provider documentation.
