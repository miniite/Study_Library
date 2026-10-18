---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/object_privileges/01_Requirements_Manage_privileges_on"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/object-privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hive metastore privileges and securable objects (legacy) - Requirements + Manage privileges on objects in the Hive metastore

[← overview](<_index.md>) · [Securable objects in the Hive metastore →](<02_Securable_objects_in_the_Hive_meta.md>) · section 1/4 of [Hive metastore privileges and securable objects (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to set privileges on tables, schemas, views, functions, and subsets of these in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/object-privileges](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/object-privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- An administrator must [enable and enforce table access control](<../table_acl.md#enable-table-acl-workspace>) for the workspace.
- The cluster must be enabled for [table access control](<../table_acl.md#table-access-control>).

Note

- Data access control is *always enabled* in Databricks SQL even if table access control is *not enabled* for the workspace.
- If table access control is enabled for the workspace and you have already specified ACLs (granted and denied privileges) in the workspace, those ACLs are respected in Databricks SQL.

Privileges on data objects managed by the Hive metastore can be granted by either a workspace admin or the owner of an object. You can manage privileges for Hive metastore objects by using SQL commands.

To manage privileges in SQL, you use [GRANT](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-grant), [REVOKE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-revoke), [DENY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-deny), [MSCK](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-msck), and [SHOW GRANTS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-show-grant) statements in a notebook or the Databricks SQL query editor, using the syntax:

```sql
GRANT privilege_type ON securable_object TO principal
```

Where:

- `privilege_type` is a [Hive metastore privilege type](#privilege-types)
- `securable_object` is a [securable object in the Hive metastore](#securable-objects)
- `principal` is a user, service principal (represented by its applicationId value), or group. You must enclose users, service principals, and group names with [special characters](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-identifiers#delimited-identifiers) in backticks (`` ` ` ``). See [Principal](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-principal).

To grant a privilege to all users in your workspace, grant the privilege to the `users` group. For example:

```sql
GRANT SELECT ON TABLE <schema-name>.<table-name> TO users
```

For more information about managing privileges for objects in the Hive metastore using SQL commands, see [Privileges and securable objects in the Hive metastore](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-privileges-hms).

You can also manage table access control in a fully automated setup using the [Databricks Terraform](<../../23_Developers/terraform/_index.md>) provider and [databricks\_sql\_permissions](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/sql_permissions#example-usage).

## Object ownership

When table access control is enabled on a cluster or SQL warehouse, a user who creates a schema, table, view, or function
becomes its owner. The owner is granted all privileges and can grant privileges to other users.

Groups may own objects, in which case all members of that group are considered owners.

Either the owner of an object or a workspace admin can transfer ownership of an object using the following command:

```sql
ALTER <object> OWNER TO `<user-name>@<user-domain>.com`
```

Note

When table access control is disabled on a cluster or SQL warehouse, owners are not registered when a schema, table, or view is created. A workspace admin must assign an owner to the object using the `ALTER <object> OWNER TO` command.
