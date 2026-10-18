---
id: "TOOLS/Databricks/MS_Learn/19_Apps/permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/permissions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure permissions for a Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/permissions)

<!-- explainer:start -->
> **From Microsoft Learn** - This article explains how to configure and manage user permissions for your app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/permissions](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/permissions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Permissions control what users can do with Databricks apps, such as accessing, managing, and sharing apps. This is different from authentication, which verifies a user's identity. Permissions determine what actions the user is authorized to perform within the app.

## Permission levels

- `CAN MANAGE` - Can manage app settings and permissions, including the ability to edit and delete the app. Includes all `CAN USE` capabilities.
- `CAN USE` - Can run and interact with the app but can't modify or manage it.

Only users with `CAN MANAGE` permissions can assign or revoke permissions on an app.

## Assign permissions in the Databricks apps UI

Manage who can view, run, or modify a Databricks app by assigning permissions directly in the Databricks Apps UI.

1. Navigate to the app overview tab.
2. Click **Share**.
3. Use the dropdown to choose a user, group, or service principal.
4. Select the appropriate permission level (`CAN USE` or `CAN MANAGE`).
5. Click **Add**, then **Save** to apply changes.

## Organization permissions

Configure organization-level permissions for your app using one of the following options:

- **Only people with access can use:** Only users, groups, and service principals explicitly granted permissions in the permissions modal can access the app.
- **Anyone in my organization can use:** All users and service principals in the current Azure Databricks account (the `All account users` group) receive `CAN USE` permissions. Users and service principals explicitly granted `CAN MANAGE` permissions retain those elevated permissions, which are stored separately.

JIT-provisioned users must still authenticate through your organization's identity provider and be recognized by Azure Databricks as account users. You can grant these users `CAN USE` access to apps, even if they don't have access to any workspace. However, access depends on the workspace authentication policy. For example, if PrivateLink is enabled, Azure Databricks might fall back to workspace-level authentication. In this case, access is blocked for users who connect through the Azure Databricks public endpoint.

You can't make Databricks apps public. Anonymous access and bypassing single sign-on (SSO) are not supported. To give access to external collaborators, use identity federation with SCIM and JIT provisioning to onboard users through your identity provider without granting full workspace access.

## Permissions versus authorization

In Databricks Apps, it’s important to distinguish between **permissions** and **authorization**, which are related but separate concepts.

- **Permissions** are assigned at the workspace level and define who within the workspace can manage or use an app. Permissions control access to the app itself, such as who can deploy, update, or run it. Permissions don't control what data the app or its users can access.
- **Authorization** refers to controlling access to data and resources, and has two sub-categories:

  - **User authorization** - When users authenticate to an app, Azure Databricks forwards their identity to the app runtime. This enables Unity Catalog and other data access policies to enforce permissions based on the user’s identity, restricting what data the app can access on their behalf.
  - **App authorization** - The app runs using a service principal with its own permissions to access required Azure Databricks resources. This authorization governs what the app itself can do independently of any user.

In summary, permissions control workspace-level access to the app (who can use or manage it), while authorization governs data-level and resource access, including both user identity-based access and app service principal access.

For more information, see [Configure authorization in a Databricks app](<auth/_index.md>).

## App entitlements

Any user in a workspace can create Databricks Apps, similar to other serverless products. However, the following entitlements control different aspects of app access:

- **App access and management:** Who can access and manage the app, controlled through permissions levels
- **Service principal permissions:** The permissions assigned to the app's dedicated service principal
- **User consent:** Whether a user consents to allow the app to use their identity for user authorization
- **User permissions:** The underlying Unity Catalog and workspace permissions of users accessing the app

## Best practices for permissions

Follow these best practices to manage Databricks app permissions securely:

- Follow the principle of least privilege by granting only the permissions necessary for each user’s role.
- Prefer assigning `CAN USE` permission unless users require management capabilities.
- Use groups or service principals to efficiently manage permissions at scale.
