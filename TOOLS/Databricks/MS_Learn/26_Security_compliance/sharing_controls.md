---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/sharing_controls"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/sharing-controls"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workspace asset sharing controls

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/sharing-controls)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to prevent groups from sharing workspace assets they own in Databricks, to stop sensitive data from leaking to unauthorized users.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/sharing-controls](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/sharing-controls); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When users assume a role, they can create workspace assets (notebooks, SQL queries, SQL warehouses, jobs) that the role owns. By default, the role can share those assets with other workspace users. Without additional controls, a user acting as a role with access to sensitive data can build a dashboard on that data and share it with users who lack access.

To prevent this, Azure Databricks provides a workspace-level setting that restricts specific groups (typically those used as roles for [exclusive access](<exclusive_access/_index.md>)) from sharing workspace assets they own.

## Requirements

You must be a workspace administrator to configure workspace asset sharing controls.

## How the restriction applies

The restriction applies **only when a user or service principal is acting as a listed group** (that is, has assumed it as a role). This includes acting as the listed group directly or as a member of a group nested under a listed group. When acting as their user identity, users and service principals can still share workspace assets they own or can manage, even if they are members of a listed group.

This scope is intentional. It lets admins create isolation boundaries around roles used for exclusive access without curtailing day-to-day collaboration for users acting as their user identity.

- A user acting as their user identity can share any workspace asset they own or can manage, even if they are a member of a listed group.
- A user acting as a listed group cannot share workspace assets owned by that group, even with **Can Manage** permission on the asset.
- A user acting as a group nested under a listed group is also restricted. For example, if the list contains `clinical-trial-1`, and `clinical-trial-1-analysts` is nested under it, users acting as `clinical-trial-1-analysts` are also restricted.

## Limits and constraints

The following limits apply to the list of restricted groups:

- **System groups can't be added**: System groups, such as `all account users`, `admins`, `users`, and `account admins`, can't be added to the restrict sharing list. This restriction can't be overridden.
- **Group count**: By default, you can add up to 100 groups to the restrict sharing list. Contact your Azure Databricks account team if you need a higher limit.

## Configure sharing controls

To restrict a group from sharing workspace assets it owns:

1. In the Azure Databricks workspace, click your username in the upper right and select **Settings**.
2. Click the **Advanced** tab.
3. Find **Restrict sharing for groups**.
4. Click the edit button.
5. Browse, search for, and select the groups you want to restrict.
6. Click **Save**.

## Verify the restriction

To verify that the restriction is working:

1. Assume a restricted role using any of the supported methods. See [Switch roles](<switch_roles.md>).
2. Open or create a workspace asset owned by the role (for example, a notebook).
3. Attempt to share the asset.

The share option is unavailable for assets owned by restricted roles.

## Next steps

| Resource | Description |
| --- | --- |
| [Model exclusive access](<exclusive_access/_index.md>) | Apply patterns for setting up exclusive access with either an account-local group or a group synced from Microsoft Entra ID. |
| [Switch roles](<switch_roles.md>) | Assume a role using the role switcher, dedicated access mode clusters, the CLI, the API, or third-party BI tools. |
| [Role-based access control (RBAC) limitations](<limitations.md>) | Understand which Azure Databricks features are not supported or only partially supported when acting as a role. |
