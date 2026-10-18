---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_terraform/04_Step_1_Starting_state_Provisioned"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your Terraform configuration to use Autoscaling resources - Step 1: Starting state (Provisioned)

[← Resource mapping](<03_Resource_mapping.md>) · [Step 2 (Apply 1): Adopt the Autoscaling resources →](<05_Step_2_Apply_1_Adopt_the_Autoscali.md>) · section 4/8 of [Update your Terraform configuration to use Autoscaling resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Update an existing Terraform configuration from Lakebase Provisioned to Lakebase Autoscaling using import blocks. Covers database instances, catalogs, and synced tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your starting configuration looks like this. The names `my-instance`, `my-child`, `my-catalog`, `my_db`, and `main.default.orders` are placeholders; use whatever names your real resources already have. The root instance here is HA (a primary plus a readable secondary); if yours isn't, leave out `node_count` and `enable_readable_secondaries`. The catalog and synced table blocks are optional — keep only the ones your configuration already uses.

```hcl
terraform {
  required_providers {
    databricks = {
      source = "databricks/databricks"
    }
  }
}

resource "databricks_database_instance" "root" {
  name     = "my-instance"
  capacity = "CU_2"
  node_count                  = 2
  enable_readable_secondaries = true
}

resource "databricks_database_instance" "child" {
  name     = "my-child"
  capacity = "CU_2"
  parent_instance_ref = {
    name = databricks_database_instance.root.name
  }
}

resource "databricks_database_database_catalog" "cat" {
  name                          = "my-catalog"
  database_instance_name        = databricks_database_instance.root.name
  database_name                 = "my_db"
  create_database_if_not_exists = true
}

resource "databricks_database_synced_database_table" "syt" {
  name                  = "my-catalog.default.orders_synced"
  logical_database_name = databricks_database_database_catalog.cat.database_name
  spec = {
    scheduling_policy                  = "SNAPSHOT"
    source_table_full_name             = "main.default.orders"
    primary_key_columns                = ["id"]
    create_database_objects_if_missing = true
    new_pipeline_spec = {
      storage_catalog = "main"
      storage_schema  = "default"
    }
  }
}
```
