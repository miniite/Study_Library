---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/automate_with_terraform/03_Serialize_sibling_resources_with_d"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with Terraform for Lakebase - Serialize sibling resources with `depends_on`

[← Quickstart: Manage a Lakebase project with Terraform](<02_Quickstart_Manage_a_Lakebase_proje.md>) · [Additional resources →](<04_Additional_resources.md>) · section 3/4 of [Get started with Terraform for Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Get started with Terraform to create Lakebase projects, branches, and endpoints, and learn how to delete them when finished.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/automate-with-terraform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase processes only one role, database, or endpoint operation at a time within a single branch. If you declare two sibling resources of these kinds in the same branch, and Terraform doesn't already have a dependency edge between them (for example, a database referencing a role through `spec.role`), Terraform tries to create them in parallel and one fails with a conflicting-operations error.

The fix is to add an explicit `depends_on` so Terraform serializes the apply:

```hcl
resource "databricks_postgres_role" "schema_owner" {
  role_id = "schemamigrator"
  parent  = databricks_postgres_branch.main.name
  spec = {
    postgres_role    = "schemamigrator"
    membership_roles = ["DATABRICKS_SUPERUSER"]
  }
}

resource "databricks_postgres_role" "application" {
  role_id = "application"
  parent  = databricks_postgres_branch.main.name
  spec = {
    postgres_role = "application"
  }

  depends_on = [databricks_postgres_role.schema_owner]
}
```
