---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/azure-workspace"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy a workspace using Terraform

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/azure-workspace)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create Azure Databricks workspaces using Terraform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/azure-workspace](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/azure-workspace); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sample configuration uses the `azurerm` Terraform provider to deploy an Azure Databricks workspace. It assumes you have signed in to Azure (`az login`) on your local machine with an Azure user that has `Contributor` rights to your subscription.

For more information about the `azurerm` Terraform plugin for Databricks, see [azurerm\_databricks\_workspace](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/databricks_workspace).

## Simple setup

```
terraform {
  required_providers {
    azurerm =  "~> 2.33"
    random = "~> 2.2"
  }
}

provider "azurerm" {
  features {}
}

variable "region" {
  type = string
  default = "westeurope"
}

resource "random_string" "naming" {
  special = false
  upper   = false
  length  = 6
}

data "azurerm_client_config" "current" {
}

data "external" "me" {
  program = ["az", "account", "show", "--query", "user"]
}

locals {
  prefix = "databricksdemo${random_string.naming.result}"
  tags = {
    Environment = "Demo"
    Owner       = lookup(data.external.me.result, "name")
  }
}

resource "azurerm_resource_group" "this" {
  name     = "${local.prefix}-rg"
  location = var.region
  tags     = local.tags
}

resource "azurerm_databricks_workspace" "this" {
  name                        = "${local.prefix}-workspace"
  resource_group_name         = azurerm_resource_group.this.name
  location                    = azurerm_resource_group.this.location
  sku                         = "premium"
  managed_resource_group_name = "${local.prefix}-workspace-rg"
  tags                        = local.tags
}

output "databricks_host" {
  value = "https://${azurerm_databricks_workspace.this.workspace_url}/"
}
```

## Provider configuration

In [Manage Databricks workspaces using Terraform](<workspace_management/_index.md>), use the [special configurations for Azure](https://registry.terraform.io/providers/databricks/databricks/latest/docs#special-configurations-for-azure):

```
provider "databricks" {
  host = azurerm_databricks_workspace.this.workspace_url
}
```
