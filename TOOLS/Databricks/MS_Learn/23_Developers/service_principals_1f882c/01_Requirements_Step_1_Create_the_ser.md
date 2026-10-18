---
id: "TOOLS/Databricks/MS_Learn/23_Developers/service_principals_1f882c/01_Requirements_Step_1_Create_the_ser"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Provision a service principal by using Terraform - Requirements + Step 1: Create the service principal

[← overview](<_index.md>) · [Step 2: Add the service principal to the Azure Databricks workspace →](<02_Step_2_Add_the_service_principal_t.md>) · section 1/3 of [Provision a service principal by using Terraform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to use Terraform to provision service principals for Azure Databricks automation scenarios.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/service-principals](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- The Terraform CLI. See [Download Terraform](https://www.terraform.io/downloads.html).
- The Azure CLI, logged in to the target Microsoft Entra ID subscription by running the `az login` command. To log in with a user account or service principal, see [Sign in with the Azure CLI](<../azure_cli_login.md>).

If you already have a Microsoft Entra ID managed service principal available, skip ahead to Step 2.

1. In your terminal, create an empty directory and then switch to it. (Each separate set of Terraform configuration files must be in its own directory.) For example: `mkdir terraform_azure_service_principal_demo && cd terraform_azure_service_principal_demo`.

   ```bash
   mkdir terraform_azure_service_principal_demo && cd terraform_azure_service_principal_demo
   ```
2. In this empty directory, create a file named `main.tf`. Add the following content to this file, and then save the file.

   ```
   variable "azure_service_principal_display_name" {
     description = "A display name for the <entra-service-principal>."
     type        = string
   }

   terraform {
     required_providers {
       azuread = {
         source  = "hashicorp/azuread"
       }
     }
   }

   provider "azurerm" {
     features {}
   }

   resource "azuread_application" "this" {
     display_name = var.azure_service_principal_display_name
   }

   resource "azuread_service_principal" "this" {
     application_id = azuread_application.this.application_id
   }

   resource "time_rotating" "month" {
     rotation_days = 30
   }

   resource "azuread_service_principal_password" "this" {
     service_principal_id = azuread_service_principal.this.object_id
     rotate_when_changed  = { rotation = time_rotating.month.id }
   }

   output "azure_client_id" {
     description = "The Azure AD service principal's application (client) ID."
     value       = azuread_application.this.application_id
   }

   output "azure_client_secret" {
     description = "The Azure AD service principal's client secret value."
     value       = azuread_service_principal_password.this.value
     sensitive   = true
   }
   ```
3. In the same directory, create a file named `terraform.tfvars`. Add the following content to this file, replacing the following value, and then save the file:

   - Replace the `azure_service_principal_display_name` value with a display name for the Microsoft Entra ID service principal.

   ```
   azure_service_principal_display_name = "<A display name for the <entra-service-principal>>"
   ```
4. Initialize the working directory containing the `main.tf` file by running the `terraform init` command. For more information, see [Command: init](https://developer.hashicorp.com/terraform/cli/commands/init) on the Terraform website.

   ```bash
   terraform init
   ```
5. Check whether there are any syntax errors in the configuration by running the `terraform validate` command. For more information, see [Command: validate](https://developer.hashicorp.com/terraform/cli/commands/validate) on the Terraform website.

   ```bash
   terraform validate
   ```
6. Apply the changes required to reach the desired state of the configuration by running the `terraform apply` command. For more information, see [Command: apply](https://developer.hashicorp.com/terraform/cli/commands/apply) on the Terraform website.

   ```bash
   terraform apply
   ```

After you create the service principal, copy the `azure_client_id` and `azure_client_secret` output values, as you will need them later.

To get the `azure_client_secret` value, see the value of `outputs.client_secret.value` in the `terraform.tfstate` file, which is in the working directory containing the `main.tf` file.
