---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_groups/04_Create_and_manage_the_databricks_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage groups - Create and manage the `databricks_pii_access` group

[← Add members to a group](<03_Add_members_to_a_group.md>) · [Change the name of a group →](<05_Change_the_name_of_a_group.md>) · section 4/10 of [Manage groups](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Learn how admins create and manage Azure Databricks groups. Groups make it easier to assign access to workspaces, data, and other securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL statements and definitions can contain sensitive information such as customer names, email addresses, or other personally identifiable information (PII). The `databricks_pii_access` account-level group controls access to unmasked query text in the following places:

- Query history system table. See [Access masked statement text](<../query_history/_index.md>).
- Audit log system table. See [Access masked request parameters](<../audit_logs.md#request-params-masking>).
- [Query History API](https://docs.databricks.com/api/query-history/v1/list-queries)
- [List Queries API](https://docs.databricks.com/api/workspace/queries/list)

Account admins and members of the group can read the full query text.

The `databricks_pii_access` group is not created for you. An account admin must create it. The group name is case-sensitive.

Create the group and manage membership using any of these methods:

- Account console. See [Add groups to your account](#add-group).
- Account Groups API. See [Manage groups using the API](#manage-groups-api).
- System for Cross-domain Identity Management (SCIM) provisioning. See [Sync users and groups from Microsoft Entra ID using SCIM](<../scim.md>).
- Automatic identity management. See [Automatic identity management](<../automatic_identity_management/_index.md>).

Important

Create `databricks_pii_access` in the account console, or provision it from your identity provider as an account admin. Do not create this group from workspace admin settings. Workspace admins who create a group automatically receive **Manage** permission on that group and can change who sees unmasked query text.

If `databricks_pii_access` was created from workspace admin settings, an account admin can revoke workspace admin **Manage** permission on the group:

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click **User management**.
3. On the **Groups** tab, click `databricks_pii_access`.
4. Click the **Permissions** tab.
5. Remove **Manage** from workspace admins. See [Manage permissions on a group](#manage-group-roles-account).

After you add members, principals in `databricks_pii_access` can read unmasked query text. Review dashboards, alerts, and jobs that read query text and confirm that the principal running each workload is in the group.

Note

Workspace admins are not automatically members of `databricks_pii_access`.
