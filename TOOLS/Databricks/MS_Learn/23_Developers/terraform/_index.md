---
id: "TOOLS/Databricks/MS_Learn/23_Developers/terraform"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Terraform provider

**Learn page, split into 4 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage entire Databricks workspaces along with the rest of cloud infrastructure using a flexible, powerful tool.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[HashiCorp Terraform](https://www.terraform.io/) is a popular open source tool for creating safe and predictable cloud infrastructure across several cloud providers. You can use the [Databricks Terraform provider](https://registry.terraform.io/providers/databricks/databricks/latest) to manage your Azure Databricks workspaces and the associated cloud infrastructure using a flexible, powerful tool. The goal of the Databricks Terraform provider is to support all Databricks REST APIs, supporting automation of the most complicated aspects of deploying and managing your data platforms. Databricks customers are using the Databricks Terraform provider to deploy and manage clusters and jobs and to configure data access. You use the [Azure Provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs) to provision Azure Databricks workspaces.

## Sections (read in order)

1. [Getting started](<01_Getting_started.md>)
2. [Sample configuration](<02_Sample_configuration.md>)
3. [Testing](<03_Testing.md>)
4. [Additional resources](<04_Additional_resources.md>)
