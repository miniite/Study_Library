---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manage_privileges/03_Manage_object_ownership"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage privileges in Unity Catalog - Manage object ownership

[← Show, grant, and revoke privileges](<02_Show_grant_and_revoke_privileges.md>) · [overview ↑](<_index.md>) · section 3/3 of [Manage privileges in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Grant, revoke, and inspect privileges on Unity Catalog securable objects, and manage object ownership.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### View an object's owner

You can use **Catalog Explorer** or SQL statements to view an object's owner.

**Permissions required**: Any user with the `BROWSE` privilege on the object or a parent of the object can view the object owner.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the object, such as a catalog, schema, table, view, volume, external location, or storage credential.

   How to navigate to the object depends on the object. Catalogs, schemas, and the contents of schemas (such as tables and volumes) are selectable in the left **Catalog** pane. You can find other objects, such as external locations or OpenSharing shares, by clicking the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon above the Catalog pane and selecting the object category from the menu.

   For most objects, the owner is displayed on the **Overview** tab on the object details page. For some objects, such as external locations, it is displayed at the top of the object details page.

#### SQL

Run the following SQL command in a notebook or SQL query editor. Replace the placeholder values:

- `<securable-type>`: The type of securable, such as `CATALOG` or `TABLE`.
- `<catalog>`: The parent catalog if you are viewing a schema or the contents of a schema.
- `<schema>`: The parent schema if you are viewing the contents of a schema, such as a table or view.
- `<securable-name>`: The name of the securable object.

```
DESCRIBE <securable-type> EXTENDED <catalog>.<schema>.<securable-name>;
```

### Transfer ownership

You can use **Catalog Explorer** or SQL statements to transfer an object's owner.

**Permissions required**: You can transfer object ownership if you are the current owner, a metastore admin, the owner of the container (the catalog for a schema, the schema for a table), or a user with the `MANAGE` privilege on the object. OpenSharing share objects are an exception: only a metastore admin can transfer share ownership.

To prevent privilege escalations, only a metastore admin can transfer ownership of a view, function, or model to any user, service principal, or group in the account. Current owners and users with the `MANAGE` privilege are restricted to transferring ownership to their username or to a group that they are member of.

Tip

Transferring ownership of a view or metric view to a group enables collaborative editing. When a group owns a view or metric view, all group members can edit its definition while data access remains limited to what the group has permission to see. For detailed guidance, see [Enable collaborative editing](<../manage.md#collaborative-editing>).

Note

Materialized views and streaming tables created with Databricks SQL can have ownership transferred. For details see [Change the owner of a materialized view](<../../09_Data_warehousing/materialized_configure.md#change-owner>) and [Change the owner of a streaming table](<../../09_Data_warehousing/streaming/_index.md>).

Materialized views and streaming tables created with Lakeflow pipelines can't have their ownership directly transferred. Instead, change the run-as user of the pipeline that owns the datasets. With the next refresh, the owner will be updated to the run-as user. See [Set the run-as user](<../../07_Data_Engineering/configure_pipeline/_index.md>).

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the object, such as a catalog, schema, table, view, external location, or storage credential.

   How to navigate to the object depends on the object. Catalogs, schemas, and the contents of schemas (such as tables and volumes) are selectable in the left **Catalog** pane. You can find other objects, such as external locations or OpenSharing shares, by clicking the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon above the Catalog pane and selecting the object category from the menu.

   For most objects, the owner is displayed on the **Overview** tab on the object details page. For some objects, such as external locations, it is displayed at the top of the object details page.
3. Click the ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) edit icon next to the **Owner**.
4. Search for and select a group, user, or service principal.
5. Click **Save**.

#### SQL

Run the following SQL command in a notebook or SQL query editor. Replace the placeholder values:

- `<securable-type>`: The type of securable object, such as `CATALOG` or `TABLE`. `METASTORE` is not supported as a securable object in this command.
- `<securable-name>`: The name of the securable. If you are modifying a schema or the contents of a schema, you must use the complete three-level namespace (`catalog.schema.object`), unless you have already specified the parent catalog and/or schema.
- `<principal>` is a user, service principal (represented by its applicationId value), or group. You must enclose users, service principals, and group names that include [special characters](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-identifiers#delimited-identifiers) in backticks (`` ` ` ``). See [Principal](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-principal).

```sql
ALTER <securable-type> <securable-name> OWNER TO <principal>;
```

For example, to transfer ownership of the `orders` table to the `accounting` group:

```sql
ALTER TABLE mycatalog.myschema.orders OWNER TO `accounting`;
```
