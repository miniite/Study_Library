---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/system_group_entitlements_migration/05_Considerations_and_best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workspace entitlement control - Considerations and best practices

[← Verify the changes](<04_Verify_the_changes.md>) · [overview ↑](<_index.md>) · section 5/5 of [Migrate workspace entitlement control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to migrate a workspace to the new behavior where you choose entitlements when adding principals, and how the users and admins system groups change.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration](https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Consider the following when you migrate a workspace:

- **Adding principals after migration**: After the new behavior is enabled, you select each principal's entitlements when you add them to the workspace. To grant authoring permissions, select **Workspace access** or **Databricks SQL access**. To add a view-only consumer, grant only **Consumer access**. For more information, see [What is consumer access?](<../../11_Genie/consumers.md>) and [Use Genie One](<../../11_Genie/genie_one/_index.md>).

  Note

  When a principal is added to a workspace through an API or Terraform without any entitlements specified, to maintain backward compatibility, the principal is granted the entitlements that were previously granted to the workspace `users` group. To control a principal's entitlements, specify which entitlements to grant as part of workspace assignment. Azure Databricks recommends the following REST APIs and Terraform resources to perform workspace assignment:

  - Workspace-level: [REST API](https://docs.databricks.com/api/iam/v2/create-workspace-assignment-proxy), [Terraform](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/workspace_iam_workspace_assignment_v2)
  - Account-level: [REST API](https://docs.databricks.com/api/iam/v2/create-workspace-assignment), [Terraform](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/account_iam_workspace_assignment_v2)
- **Managing the clone group**: The `users-clone-<TIMESTAMP>` group is a standard workspace-local group. Manage its membership and entitlements like any other group. See [Manage groups](<../../25_Administration/manage_groups/_index.md>).
- **Opting out**: If you opt out after migrating, the `users-clone-<TIMESTAMP>` group remains. You can keep and manage it, or delete it manually.
- **Coordination with identity providers**: If you use SCIM provisioning to sync users and groups, coordinate this change with your identity management processes so the clone group is preserved. See [Sync users and groups from Microsoft Entra ID using SCIM](<../../25_Administration/scim.md>).

## What's next

After migrating a workspace, you might want to:

- Manage group membership to grant authoring permissions to principals by adding them to the clone group. See [Manage groups](<../../25_Administration/manage_groups/_index.md>).
- Review and adjust entitlements for individual principals or groups. See [Manage entitlements](<../entitlements.md>).
- Learn more about the consumer access experience. See [What is consumer access?](<../../11_Genie/consumers.md>) and [Use Genie One](<../../11_Genie/genie_one/_index.md>).
- Configure data governance controls for consumer users. See [Row filters and column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>).
