---
id: "TOOLS/Databricks/MS_Learn/23_Developers/workspace_management/01_Standard_functionality"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/workspace-management"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Databricks workspaces using Terraform - Standard functionality

[← overview](<_index.md>) · [Workspace security →](<02_Workspace_security.md>) · section 1/3 of [Manage Databricks workspaces using Terraform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to manage Azure Databricks workspace resources, such as Azure Databricks secrets, access tokens, notebooks, jobs, and clusters, by using Terraform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/workspace-management](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/terraform/workspace-management); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These resources do not require administrative privileges. More documentation is available at the dedicated pages [databricks\_secret\_scope](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/secret_scope), [databricks\_token](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/token), [databricks\_secret](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/secret), [databricks\_notebook](https://registry.terraform.io/providers/databricks/databricks/latest/docs/data-sources/notebook), [databricks\_job](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/job), [databricks\_cluster](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/cluster), [databricks\_cluster\_policy](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/cluster_policy), [databricks\_instance\_pool](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/instance_pool).

```
resource "databricks_secret_scope" "this" {
  name = "demo-${data.databricks_current_user.me.alphanumeric}"
}

resource "databricks_token" "pat" {
  comment          = "Created from ${abspath(path.module)}"
  lifetime_seconds = 3600
}

resource "databricks_secret" "token" {
  string_value = databricks_token.pat.token_value
  scope        = databricks_secret_scope.this.name
  key          = "token"
}

resource "databricks_notebook" "this" {
  path     = "${data.databricks_current_user.me.home}/Terraform"
  language = "PYTHON"
  content_base64 = base64encode(<<-EOT
    token = dbutils.secrets.get('${databricks_secret_scope.this.name}', '${databricks_secret.token.key}')
    print(f'This should be redacted: {token}')
    EOT
  )
}

resource "databricks_job" "this" {
  name = "Terraform Demo (${data.databricks_current_user.me.alphanumeric})"

  task {
    task_key = "demo_task"
    new_cluster {
      num_workers   = 1
      spark_version = data.databricks_spark_version.latest.id
      node_type_id  = data.databricks_node_type.smallest.id
    }
    notebook_task {
      notebook_path = databricks_notebook.this.path
    }
  }

  email_notifications {}
}

resource "databricks_cluster" "this" {
  cluster_name = "Exploration (${data.databricks_current_user.me.alphanumeric})"
  spark_version           = data.databricks_spark_version.latest.id
  instance_pool_id        = databricks_instance_pool.smallest_nodes.id
  autotermination_minutes = 20
  autoscale {
    min_workers = 1
    max_workers = 10
  }
}

resource "databricks_cluster_policy" "this" {
  name = "Minimal (${data.databricks_current_user.me.alphanumeric})"
  definition = jsonencode({
    "dbus_per_hour" : {
      "type" : "range",
      "maxValue" : 10
    },
    "autotermination_minutes" : {
      "type" : "fixed",
      "value" : 20,
      "hidden" : true
    }
  })
}

resource "databricks_instance_pool" "smallest_nodes" {
  instance_pool_name = "Smallest Nodes (${data.databricks_current_user.me.alphanumeric})"
  min_idle_instances = 0
  max_capacity       = 30
  node_type_id       = data.databricks_node_type.smallest.id
  preloaded_spark_versions = [
    data.databricks_spark_version.latest.id
  ]

  idle_instance_autotermination_minutes = 20
}

output "notebook_url" {
  value = databricks_notebook.this.url
}

output "job_url" {
  value = databricks_job.this.url
}
```
