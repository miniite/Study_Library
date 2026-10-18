---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_roles/04_Reset_a_password"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage roles - Reset a password

[← Manage password connections](<03_Manage_password_connections.md>) · [overview ↑](<_index.md>) · section 4/4 of [Manage roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Create, manage, and configure database Postgres roles in Lakebase Postgres projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can reset the password for native Postgres password roles. OAuth roles use OAuth tokens for authentication and don't have passwords to reset.

To reset a role's password:

1. Navigate to your branch's **Roles & Databases** tab in the Lakebase App.
2. Select **Reset password** from the role menu and click **Reset**.
3. Copy the new generated password.

Note

Resetting a password in the Lakebase App resets the password to a generated value with 60-bit entropy. To set your own password value, you can reset the password using the [SQL editor](<../sql_editor.md>) or an SQL client like psql with the following syntax:

```sql
ALTER USER user_name WITH PASSWORD 'new_password';
```

The password should have at least 12 characters with a mix of lowercase, uppercase, number, and symbol characters. User-defined passwords are validated at creation time to ensure 60-bit entropy.

### Get a new OAuth token

If you're using OAuth authentication and need a new OAuth token (tokens expire after one hour), you can get one from the Connect modal:

1. Navigate to your project in the Lakebase App.
2. Click **Connect** to open the database connection modal.
3. Select your OAuth role from the **Roles** dropdown.
4. Click **Copy OAuth Token** to copy a new token.

Learn more: [Connect with an OAuth role](<../connect_overview.md#connect-oauth>) | [About authentication](<../authentication/_index.md>)

## Delete a role

Important

Deleting a role is a permanent action that cannot be undone, and you cannot delete a role that owns a database. The database must be deleted before deleting the role that owns the database.

To delete a role:

1. Navigate to your branch's **Roles & Databases** tab in the Lakebase App.
2. Select **Delete role** from the role menu and confirm the deletion.

Note

Managing database roles requires the **CAN MANAGE** or **CAN USE** [project permission](<../manage_project_permissions/_index.md>). If you don't have the required permission, you will see a "Permissions required" message when attempting a role-related action. Contact a workspace admin to request access. For more information, see [Manage project permissions](<../manage_project_permissions/_index.md>).
