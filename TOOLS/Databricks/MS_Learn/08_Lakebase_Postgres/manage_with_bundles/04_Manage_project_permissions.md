---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_with_bundles/04_Manage_project_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage Lakebase with Declarative Automation Bundles - Manage project permissions

[← 6. Clean up resources](<03_6_Clean_up_resources.md>) · [overview ↑](<_index.md>) · section 4/4 of [Manage Lakebase with Declarative Automation Bundles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Get started with Declarative Automation Bundles to create Lakebase projects, branches, and endpoints, and learn how to manage them using infrastructure as code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-with-bundles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase projects support the `CAN_CREATE`, `CAN_USE`, and `CAN_MANAGE` permission levels. All workspace users have `CAN_CREATE` by default, so you assign only `CAN_USE` or `CAN_MANAGE` in a bundle. For details about each level, see [Lakebase project ACLs](<../../26_Security_compliance/access_control/_index.md>).

Declare project permissions using the `permissions` field on a `postgres_projects` resource. Each entry grants a permission level to a user, group, or service principal:

```yaml
postgres_projects:
  my_project:
    project_id: my-project
    permissions:
      - service_principal_name: <sp-application-id>
        level: CAN_MANAGE
```

You can also manage permissions separately using the [Permissions API, CLI, or SDK](<../grant_permissions_programmatically.md>).

## Additional resources

- [Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>)
- [Declarative Automation Bundles resources reference](<../../23_Developers/resources/_index.md>)
- [Manage Lakebase projects](<../manage_projects.md>)
- [Manage branches](<../branches/_index.md>)
- [Branch-based development tutorial](<../dev_workflow_tutorial.md>)
- [Get started with Terraform for Lakebase](<../automate_with_terraform/_index.md>)
