---
id: "TOOLS/Databricks/MS_Learn/23_Developers/workspace_management"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/workspace-management"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Databricks workspaces using Terraform

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/workspace-management)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage Azure Databricks workspace resources, such as Azure Databricks secrets, access tokens, notebooks, jobs, and clusters, by using Terraform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/workspace-management](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/workspace-management); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows how to manage resources in an [Azure Databricks workspace](<../azure_workspace.md>) using the [Databricks Terraform provider](<../terraform/_index.md>).

The following configuration blocks initialize the most common variables, [databricks\_spark\_version](https://registry.terraform.io/providers/databricks/databricks/latest/docs/data-sources/spark_version), [databricks\_node\_type](https://registry.terraform.io/providers/databricks/databricks/latest/docs/data-sources/node_type), and [databricks\_current\_user](https://registry.terraform.io/providers/databricks/databricks/latest/docs/data-sources/current_user).

```
terraform {
  required_providers {
    databricks = {
      source  = "databricks/databricks"
    }
  }
}

provider "databricks" {}

data "databricks_current_user" "me" {}
data "databricks_spark_version" "latest" {}
data "databricks_node_type" "smallest" {
  local_disk = true
}
```

## Sections (read in order)

1. [Standard functionality](<01_Standard_functionality.md>)
2. [Workspace security](<02_Workspace_security.md>)
3. [Storage](<03_Storage.md>)
