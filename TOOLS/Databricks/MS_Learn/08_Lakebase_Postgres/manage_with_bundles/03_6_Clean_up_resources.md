---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_with_bundles/03_6_Clean_up_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Lakebase with Declarative Automation Bundles - 6. Clean up resources

[← 1. Create a bundle configuration](<02_1_Create_a_bundle_configuration.md>) · [Manage project permissions →](<04_Manage_project_permissions.md>) · section 3/4 of [Manage Lakebase with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Get started with Declarative Automation Bundles to create Lakebase projects, branches, and endpoints, and learn how to manage them using infrastructure as code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you're done with the Lakebase project, you can delete it to free up resources.

Use `databricks bundle destroy` to tear down the resources the bundle created:

```bash
databricks bundle destroy
```

This cascades to delete the project and all of its branches, endpoints, and databases, and it clears the bundle's deployment state. By default, the project is soft-deleted and retained for 7 days, after which Lakebase permanently deletes it. You can recover the project during the retention period.

To delete only the project immediately, without removing the other resources in the bundle or waiting for the retention period, use the Databricks CLI with `--purge`:

```bash
databricks postgres delete-project projects/my-app --purge
```

`--purge` permanently deletes the project right away instead of soft-deleting it. Deleting the project this way does not update the bundle's deployment state.

Note

Creating a new project with the same `project_id` as a soft-deleted project during the 7-day retention period fails. To reuse the same project ID, recover the existing project first, force a hard deletion with `--purge`, or wait for the retention period to expire.

To recover a soft-deleted project before the 7-day retention period expires, use the CLI or API.

Tip

To prevent accidental deletion of a production project, add a `lifecycle` block to the `postgres_projects` resource in your bundle:

```yaml
resources:
  postgres_projects:
    my_app:
      project_id: 'my-app'
      lifecycle:
        prevent_destroy: true
```

This causes bundle operations to fail with an error if they attempt to destroy the resource. Remove `prevent_destroy: true` when you intentionally want to delete the project.

## Resource substitutions

The bundle configuration uses substitutions to reference resources:

- `${resources.postgres_projects.my_app.id}` - References the Lakebase project resource name
- `${resources.postgres_branches.dev_branch.id}` - References the branch resource name

This ensures proper dependency ordering during deployment. For more information about bundle substitutions, see [Substitutions](<../../23_Developers/variables/01_Substitutions.md#substitutions>).

## Available resources

For the full list of Lakebase resources supported in bundles and their configuration options, see [bundle resources](<../../23_Developers/resources/_index.md>) (postgres\_projects, postgres\_branches, postgres\_endpoints, postgres\_catalogs, postgres\_synced\_tables, postgres\_roles, postgres\_databases).
