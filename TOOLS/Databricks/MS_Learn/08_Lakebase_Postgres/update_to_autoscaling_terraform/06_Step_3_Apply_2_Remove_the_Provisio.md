---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_terraform/06_Step_3_Apply_2_Remove_the_Provisio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your Terraform configuration to use Autoscaling resources - Step 3 (Apply 2): Remove the Provisioned resources from Terraform state

[← Step 2 (Apply 1): Adopt the Autoscaling resources](<05_Step_2_Apply_1_Adopt_the_Autoscali.md>) · [Postgres roles and databases →](<07_Postgres_roles_and_databases.md>) · section 6/8 of [Update your Terraform configuration to use Autoscaling resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Update an existing Terraform configuration from Lakebase Provisioned to Lakebase Autoscaling using import blocks. Covers database instances, catalogs, and synced tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Once you are sure the Autoscaling resources are managing your database correctly, drop the original `databricks_database_instance` blocks from Terraform state. Use a `removed` block with `lifecycle.destroy = false` so Terraform stops managing the Provisioned resource without deleting any data.

Remove the `databricks_database_instance` blocks and any `databricks_database_database_catalog` / `databricks_database_synced_database_table` blocks from the configuration, then add a `removed {}` block for each.

```hcl
removed {
  from = databricks_database_synced_database_table.syt
  lifecycle {
    destroy = false
  }
}

removed {
  from = databricks_database_database_catalog.cat
  lifecycle {
    destroy = false
  }
}

removed {
  from = databricks_database_instance.child
  lifecycle {
    destroy = false  # it is crucial to set destroy = false. Not doing so results in your database being deleted.
  }
}

removed {
  from = databricks_database_instance.root
  lifecycle {
    destroy = false
  }
}
```

Run `terraform apply`.

In the plan output, you will see lines like:

```
# databricks_database_instance.root will no longer be managed by Terraform, but will not be destroyed
# (destroy = false is set in the configuration)
...
... and similar entry for each of the resource you have used removed block for.
...
```

This is expected. The data stays. Terraform just stops tracking the Provisioned resource and now manages your database through the Autoscaling resources you adopted in step 2.
