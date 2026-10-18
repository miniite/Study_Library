---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/setup_uc/06_Step_5_Grant_privileges_to_users"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog setup guide - Step 5: Grant privileges to users

[← Step 4: Create catalogs and schemas](<05_Step_4_Create_catalogs_and_schemas.md>) · [Setup checklist →](<07_Setup_checklist.md>) · section 6/8 of [Unity Catalog setup guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to set up Unity Catalog in a new Azure Databricks workspace. Configure admin roles, users, compute, and permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Unity Catalog, users have no access to data by default. Workspace admins can grant privileges to securable objects across the workspace. Databricks recommends granting privileges to groups rather than individual users. This makes access easier to manage as your team grows.

### Enable data discovery

Azure Databricks recommends granting the `BROWSE` privilege on all catalogs to the `All account users` group. `BROWSE` allows users to see that objects exist and view their metadata in Catalog Explorer without granting access to the underlying data. This enables your users to discover data and request access without requiring admins to grant permissions preemptively.

```sql
GRANT BROWSE ON CATALOG <catalog-name> TO `account users`;
```

### Grant data access

To access data in Unity Catalog, users typically need the specific privilege for the operation (such as `SELECT` to read a table) and the appropriate [usage privileges](<../permissions_concepts/02_Privileges.md#usage-privileges>) (such as `USE CATALOG` on the parent catalog, and `USE SCHEMA` on the parent schema). See [Unity Catalog permissions model concepts](<../permissions_concepts/_index.md>).

Grant these privileges only to the users and groups that need access to specific catalogs and schemas. For example, to grant read-only access to a schema, use the following SQL:

```sql
GRANT USE CATALOG ON CATALOG <catalog-name> TO `<group-name>`;
GRANT USE SCHEMA ON SCHEMA <catalog-name>.<schema-name> TO `<group-name>`;
GRANT SELECT ON SCHEMA <catalog-name>.<schema-name> TO `<group-name>`;
```

For read-write access:

```sql
GRANT USE CATALOG ON CATALOG <catalog-name> TO `<group-name>`;
GRANT USE SCHEMA ON SCHEMA <catalog-name>.<schema-name> TO `<group-name>`;
GRANT SELECT, MODIFY ON SCHEMA <catalog-name>.<schema-name> TO `<group-name>`;
```

Access patterns change over time. Use the following pages as a reference when managing privileges in Unity Catalog:

- [Unity Catalog permissions model concepts](<../permissions_concepts/_index.md>): Explains the object hierarchy, ownership, privilege inheritance, and how the Unity Catalog permissions model works.
- [Unity Catalog privileges reference](<../privileges_reference/_index.md>): Lists every privilege in Unity Catalog, what securable objects it applies to, and what it allows.
- [Manage privileges in Unity Catalog](<../manage_privileges/_index.md>): Covers how to grant, revoke, and inspect privileges on securable objects using SQL or Catalog Explorer.
