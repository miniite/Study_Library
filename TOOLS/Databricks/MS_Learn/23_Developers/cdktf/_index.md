---
id: "TOOLS/Databricks/MS_Learn/23_Developers/cdktf"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Terraform CDK Databricks Provider

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Cloud Development Kit for Terraform (CDKTF) to build, deploy, and manage Databricks resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/cdktf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

Azure Databricks does not recommend using the Cloud Development Kit for Terraform (CDKTF) for managing Databricks resources. HashiCorp has announced the [sunset of the CDKTF project](https://github.com/hashicorp/terraform-cdk?tab=readme-ov-file#sunset-notice), and the project will no longer receive active development or support.

Instead of using CDKTF, Azure Databricks recommends using the Databricks Terraform Provider directly to manage your Databricks resources. The Terraform provider is the officially supported infrastructure as code (IaC) solution for Azure Databricks. See [Databricks Terraform provider](<../terraform/_index.md>).

Note

This article covers the Cloud Development Kit for Terraform (CDKTF), which is developed by a third party. To contact the provider, see the [Terraform Community](https://www.terraform.io/community).

This article shows you how to use Python along with the [Terraform CDK Databricks Provider](https://github.com/hashicorp/cdktf-provider-databricks) and the [Cloud Development Kit for Terraform (CDKTF)](https://www.terraform.io/cdktf). The CDKTF is a third-party, infrastructure as code (IaC) platform that enables you to create, deploy, and manage Azure Databricks resources by using familiar programming languages, tools, and engineering practices. Although this article shows you how to use Python, the CDKTF supports additional languages such as TypeScript, Java, C#, and Go.

The Terraform CDK Databricks provider is based on the [Databricks Terraform provider](<../terraform/_index.md>). For more information, see [Terraform Cloud](https://cloud.hashicorp.com/products/terraform). The CDKTF is based on the [AWS Cloud Development Kit (AWS CDK)](https://aws.amazon.com/cdk/).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1: Create a CDKTF project](<02_Step_1_Create_a_CDKTF_project.md>)
3. [Step 2: Define resources](<03_Step_2_Define_resources.md>)
4. [(Optional) Step 5: Make changes to a resource](<04_Optional_Step_5_Make_changes_to_a.md>)
5. [Testing](<05_Testing.md>)
