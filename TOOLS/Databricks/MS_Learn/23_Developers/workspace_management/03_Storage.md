---
id: "TOOLS/Databricks/MS_Learn/23_Developers/workspace_management/03_Storage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/workspace-management"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Databricks workspaces using Terraform - Storage

[← Workspace security](<02_Workspace_security.md>) · [overview ↑](<_index.md>) · section 3/3 of [Manage Databricks workspaces using Terraform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to manage Azure Databricks workspace resources, such as Azure Databricks secrets, access tokens, notebooks, jobs, and clusters, by using Terraform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/workspace-management](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/workspace-management); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Depending on your preferences and needs, you can

- Manage JAR, Wheel, and Egg libraries through the [databricks\_dbfs\_file](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/dbfs_file) resource.
- List entries on DBFS with the [databricks\_dbfs\_file\_paths](https://registry.terraform.io/providers/databricks/databricks/latest/docs/data-sources/dbfs_file_paths) data source.
- Get contents of small files with the [databricks\_dbfs\_file](https://registry.terraform.io/providers/databricks/databricks/latest/docs/data-sources/dbfs_file) data source.
- Mount your Azure storage using the [databricks\_azure\_adls\_gen1\_mount](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/azure_adls_gen1_mount), [databricks\_azure\_adls\_gen2\_mount](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/azure_adls_gen2_mount), and [databricks\_azure\_blob\_mount](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/azure_blob_mount) resources.

## Advanced configuration

More documentation is available at the dedicated pages for the [databricks\_workspace\_conf](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/workspace_conf) and [databricks\_ip\_access\_list](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/ip_access_list) resources.

```
data "http" "my" {
  url = "https://ifconfig.me"
}

resource "databricks_workspace_conf" "this" {
  custom_config = {
    "enableIpAccessLists": "true"
  }
}

resource "databricks_ip_access_list" "only_me" {
  label = "only ${data.http.my.body} is allowed to access workspace"
  list_type = "ALLOW"
  ip_addresses = ["${data.http.my.body}/32"]
  depends_on = [databricks_workspace_conf.this]
}
```
