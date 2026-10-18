---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/update_to_autoscaling_terraform/05_Step_2_Apply_1_Adopt_the_Autoscali"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update your Terraform configuration to use Autoscaling resources - Step 2 (Apply 1): Adopt the Autoscaling resources

[← Step 1: Starting state (Provisioned)](<04_Step_1_Starting_state_Provisioned.md>) · [Step 3 (Apply 2): Remove the Provisioned resources from Terraform state →](<06_Step_3_Apply_2_Remove_the_Provisio.md>) · section 5/8 of [Update your Terraform configuration to use Autoscaling resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Update an existing Terraform configuration from Lakebase Provisioned to Lakebase Autoscaling using import blocks. Covers database instances, catalogs, and synced tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/update-to-autoscaling-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add the new Autoscaling resources alongside the existing Provisioned ones. Keep the existing `databricks_database_instance` blocks in the configuration — the new Autoscaling resources sit next to them.
The project and both branches use an `import` block.
The two endpoints (the `production` branch's and the child branch's) use `replace_existing = true` instead of an `import` block, because endpoints don't support standard `import` blocks today.
`terraform plan` will show the endpoints as "will be created", which is expected behavior for the migration purposes —
nothing is recreated server-side, your resources are safe.

```hcl
# In Lakebase Autoscaling, the parent database instance is represented
# by a project plus an implicitly created "production" branch.
resource "databricks_postgres_project" "root" {
  project_id = "my-instance"  # use the ID from section "Confirm your instance is on Autoscaling"
  spec       = null
}

# Branch corresponding to the parent database_instance.
resource "databricks_postgres_branch" "production" {
  branch_id = "production"
  parent    = databricks_postgres_project.root.name
  spec      = null
}

# Branch corresponding to the child database_instance.
resource "databricks_postgres_branch" "child" {
  branch_id = "my-child"
  parent    = databricks_postgres_project.root.name
  spec      = null
  # spec = null is required during adoption. Setting any spec field causes
  # Terraform to write that value on apply. Fields like source_branch,
  # source_branch_lsn, and endpoint_type are immutable in Lakebase —
  # specifying them forces Terraform to replace (delete and recreate) the
  # resource instead of importing it cleanly. After adoption is complete
  # you can populate mutable fields (such as is_protected) to manage the
  # branch going forward. To look up the source branch, read it from
  # Branch.status.source_branch.
}

# The child branch's primary read-write endpoint.
# Pick one of the spec variants from the tabs below.
resource "databricks_postgres_endpoint" "child_rw_endpoint" {
  endpoint_id = "primary"
  parent      = databricks_postgres_branch.child.name
  spec = {
    endpoint_type = "ENDPOINT_TYPE_READ_WRITE"
  }
  replace_existing = true
}

# The production branch's primary read-write endpoint. Because the parent
# instance is HA, its HA carries over here as a compute `group` (see the
# "Preserving HA" note below). If your parent instance isn't HA, drop the
# `group` and `no_suspension` and keep only `endpoint_type`. If
resource "databricks_postgres_endpoint" "production_rw_endpoint" {
  endpoint_id = "primary"
  parent      = databricks_postgres_branch.production.name
  spec = {
    endpoint_type = "ENDPOINT_TYPE_READ_WRITE"
    no_suspension = true
    group = {
      min                         = 2
      max                         = 2
      enable_readable_secondaries = true
    }
  }
  replace_existing = true
}

# Import the project. Postgres resources use the canonical
# "projects/{project_id}" form as the import ID, where project_id is
# the resource name from section "Confirm your instance is on Autoscaling",
# with "projects/" prefix stripped off.
import {
  to = databricks_postgres_project.root
  id = "projects/my-instance"
}

# Import the production branch. The Provisioned parent always maps to
# a branch named "production" on the new project.
# Use the resource name from section "Confirm your instance is on Autoscaling",
# append "/branches/production" to it.
import {
  to = databricks_postgres_branch.production
  id = "projects/my-instance/branches/production"
}

# Import the child branch. Use the resource name from section
# "Confirm your instance is on Autoscaling", same as when importing
# the "production" branch above. The branch segment is the child instance's name.
import {
  to = databricks_postgres_branch.child
  id = "projects/my-instance/branches/my-child"
}

# The catalog. Pin `catalog_id` to the same name your
# databricks_database_database_catalog already uses, written as a
# literal so the new resource does not depend on the old one. `spec
# = null` is required during adoption — see the "Why spec = null on
# catalog and synced table" note below.
resource "databricks_postgres_catalog" "cat" {
  catalog_id = "my-catalog"
  spec       = null
}

import {
  to = databricks_postgres_catalog.cat
  id = "catalogs/my-catalog"
}

# The synced table. Pin `synced_table_id` to the same fully-qualified
# name your databricks_database_synced_database_table already uses,
# again as a literal.
# `depends_on` is required to build the correct Terraform dependency graph,
# for correct resource management.
resource "databricks_postgres_synced_table" "syt" {
  synced_table_id = "my-catalog.default.orders_synced"
  spec            = null
  depends_on = [
    databricks_postgres_catalog.cat
  ]
}

import {
  to = databricks_postgres_synced_table.syt
  id = "synced_tables/my-catalog.default.orders_synced"
}
```

For the endpoint's `spec`, choose one of the variants below.

Note

**Why `spec = null` on catalog and synced table.** Today, after `terraform import`, the catalog and synced table's `spec` comes back empty from the provider's Read (the input fields inside `spec` are treated as write-only). If you leave `spec` populated in HCL, Terraform diffs the populated HCL against the empty state and plans to destroy and re-create the resource. Setting `spec = null` gives Terraform nothing to diff, so the import sticks. Your data isn't touched — the server already has the correct configuration from when the Provisioned resources were created. The spec fields are also `IMMUTABLE` on these resources, so even if you could put values in HCL, you couldn't change them afterwards. Endpoints, projects, and branches don't need `spec = null` because their `spec` round-trips through Read correctly.

### Only import the Autoscaling resources

Adopt the existing endpoint as-is. No behavior change on the server side during the adoption.

```hcl
spec = {
  endpoint_type = "ENDPOINT_TYPE_READ_WRITE"
}
```

### Use Autoscaling feature during the import

Adopt the child endpoint **and** override its Autoscaling range in the same `terraform apply`. After the platform upgrade the endpoint is already autoscaling with a default range — MIN CU `8` for an endpoint adopted from a `CU_2` instance, scale-to-zero off. Setting limits here overrides that default range (and, on non-HA endpoints, lets you enable scale-to-zero) without a separate apply. See [Compute size](<../upgrade_to_autoscaling/_index.md>) for why MIN is `8` and how to pick MIN and MAX values.

```hcl
spec = {
  endpoint_type            = "ENDPOINT_TYPE_READ_WRITE"
  autoscaling_limit_min_cu = 4
  autoscaling_limit_max_cu = 16
}
```

Note

**Preserving HA.** The `production` endpoint above carries the parent instance's HA as a compute `group`: `min` and `max` equal the instance's `node_count`, and `enable_readable_secondaries` matches the instance. HA endpoints must set `no_suspension = true`, so an HA endpoint can't also scale to zero.

Either choice is a single `terraform apply`.

Run `terraform apply`.
