---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/iac/02_Cloud_native_Infrastructure_as_Cod"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 7: Plan Infrastructure as Code approach - Cloud-native Infrastructure as Code tools

[← Choose Infrastructure as Code tools](<01_Choose_Infrastructure_as_Code_tool.md>) · [Design deployment approach →](<03_Design_deployment_approach.md>) · section 2/6 of [Phase 7: Plan Infrastructure as Code approach](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Design Infrastructure as Code strategy using Terraform, Declarative Automation Bundles, and cloud-native tools to automate Azure Databricks deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each cloud provider offers native IaC tools for managing cloud resources. These tools can complement Terraform for cloud-specific infrastructure.

### Azure Resource Manager (ARM) templates and Bicep

Azure uses Azure Resource Manager (ARM) Templates to automate the launch, management, and destruction of infrastructure. ARM templates help provision the workspace and all workspace-level settings at an Azure resource level, but any configuration inside the workspace (for example, cluster creation, cluster policy, and Unity Catalog objects) cannot be done using ARM.

**Bicep capabilities**

As an alternative to ARM, Bicep templates can also be used to deploy Azure Azure Databricks workspaces. Bicep provides a simplified, modularized template to ARM for Azure resource deployment.

**Best practice**: Use ARM/Bicep for Azure infrastructure (for example, workspaces, VNets, storage accounts), but use Terraform for Azure Databricks workspace configuration and Unity Catalog resources.

For sample ARM/Bicep templates, see the [Azure Databricks Azure samples repository](https://github.com/Azure/azure-quickstart-templates/tree/master/quickstarts/microsoft.databricks).
