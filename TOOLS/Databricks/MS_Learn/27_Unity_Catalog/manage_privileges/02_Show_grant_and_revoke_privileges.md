---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manage_privileges/02_Show_grant_and_revoke_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage privileges in Unity Catalog - Show, grant, and revoke privileges

[← Who can manage privileges?](<01_Who_can_manage_privileges.md>) · [Manage object ownership →](<03_Manage_object_ownership.md>) · section 2/3 of [Manage privileges in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Grant, revoke, and inspect privileges on Unity Catalog securable objects, and manage object ownership.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can manage privileges for metastore objects using SQL commands, the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/), the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>), or Catalog Explorer.

In the SQL commands that follow, replace these placeholder values:

- `<privilege-type>` is a Unity Catalog privilege type. See [Privilege types](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-privileges#privilege-types).
- `<securable-type>`: The type of securable object, such as `CATALOG` or `TABLE`. See [Securable objects](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-privileges#securable-objects)
- `<securable-name>`: The name of the securable. If the securable type is `METASTORE`, do not provide the securable name. It is assumed to be the metastore attached to the workspace.
- `<principal>` is a user, service principal (represented by its applicationId value), or group. You must enclose users, service principals, and group names that include [special characters](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-identifiers#delimited-identifiers) in backticks (`` ` ` ``). See [Principal](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-principal).

### Show grants on an object

Note

Currently, users with the `MANAGE` privilege on an object cannot view all grants for that object in the `INFORMATION_SCHEMA`. Instead, the `INFORMATION_SCHEMA` only shows users their own grants on the object. This behavior will be corrected in the future.

Users with `MANAGE` privilege can view all grants on an object using SQL commands or Catalog Explorer. See [Manage privileges in Unity Catalog](<_index.md>).

**Permissions required:**

- Metastore admins, users with the `READ METADATA` or `MANAGE` privilege on the object, the owner of the object, or the owner of the catalog or schema that contains the object can see all grants on the object.
- If you do not have the above permissions, you can view only your own grants on the object.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the object, such as a catalog, schema, table, or view.
3. Go to the **Permissions** tab.

#### SQL

Run the following SQL command in a notebook or SQL query editor. You can show grants on a specific principal, or you can show all grants on a securable object.

```sql
  SHOW GRANTS [principal] ON  <securable-type> <securable-name>
```

For example, the following command shows all grants on a schema named *default* in the parent catalog named *main*:

```sql
  SHOW GRANTS ON SCHEMA main.default;
```

The command returns:

```sql
  principal     actionType     objectType objectKey
  ------------- -------------  ---------- ------------
  finance-team   CREATE TABLE  SCHEMA     main.default
  finance-team   USE SCHEMA    SCHEMA     main.default
```

### Show my grants on an object

**Permissions required:** You can always view your own grants on an object.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the object, such as a catalog, schema, table, or view.
3. Go to the **Permissions** tab.
   If you are not an object owner or metastore admin, you can view only your own grants on the object.

#### SQL

Run the following SQL command in a notebook or SQL query editor to show your grants on an object.

```sql
  SHOW GRANTS `<user>@<domain-name>` ON  <securable-type> <securable-name>
```

### Grant permissions on an object

**Permissions required:** Metastore admin, the `MANAGE` privilege on the object, the owner of the object, or the owner of the catalog or schema that contains the object.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the object, such as a catalog, schema, table, or view.
3. Go to the **Permissions** tab.
4. Click **Grant**.
5. Enter the email address for a user or the name of a group.
6. Select the permissions to grant.
7. Click **OK**.

#### SQL

Run the following SQL command in a notebook or SQL query editor.

```sql
  GRANT <privilege-type> ON <securable-type> <securable-name> TO <principal>
```

For example, the following command grants a group named *finance-team* access to create tables in a schema named *default* with the parent catalog named *main*:

```sql
  GRANT CREATE TABLE ON SCHEMA main.default TO `finance-team`;
  GRANT USE SCHEMA ON SCHEMA main.default TO `finance-team`;
  GRANT USE CATALOG ON CATALOG main TO `finance-team`;
```

Note that registered models are a type of function. To grant a privilege on a model, you must use `GRANT ON FUNCTION`. For example, to grant the group `ml-team-acme` the `EXECUTE` privilege on the model `prod.ml_team.iris_model`, you'd use:

```sql
  GRANT EXECUTE ON FUNCTION prod.ml_team.iris_model TO `ml-team-acme`;
```

### Revoke permissions on an object

**Permissions required:** Metastore admin, the `MANAGE` privilege on the object, the owner of the object, or the owner of the catalog or schema that contains the object.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the object, such as a catalog, schema, table, or view.
3. Go to the **Permissions** tab.
4. Select a privilege that has been granted to a user, service principal, or group.
5. Click **Revoke**.
6. To confirm, click **Revoke**.

#### SQL

Run the following SQL command in a notebook or SQL query editor.

```sql
  REVOKE <privilege-type> ON <securable-type> <securable-name> FROM <principal>
```

For example, the following command revokes a group named *finance-team* access to create tables in a schema named *default* with the parent catalog named *main*:

```sql
  REVOKE CREATE TABLE ON SCHEMA main.default FROM `finance-team`;
```

A `REVOKE` statement succeeds even if the specified privileges were not granted in the first place. It ensures that the privileges are not present, regardless of their previous state.

### Show grants on a metastore

**Permissions required:** Metastore admin or account admin. You can also view your own grants on a metastore.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **Metastore**.
3. Click the **Permissions** tab.

#### SQL

Run the following SQL command in a notebook or SQL query editor. You can show grants on a specific principal, or you can show all grants on a metastore.

```sql
  SHOW GRANTS [principal] ON METASTORE
```

### Grant permissions on a metastore

**Permissions required:** Metastore admin or account admin.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **Metastore**.
3. On the **Permissions** tab, click **Grant**.
4. Enter the email address for a user or the name of a group.
5. Select the permissions to grant.
6. Click **OK**.

#### SQL

1. Run the following SQL command in a notebook or SQL query editor.

   ```sql
   GRANT <privilege-type> ON METASTORE TO <principal>;
   ```

   When you grant privileges on a metastore, you do not include the metastore name, because the metastore that is attached to your workspace is assumed.

### Revoke permissions on a metastore

**Permissions required:** Metastore admin or account admin.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **Metastore**.
3. On the **Permissions** tab, select a user or group and click **Revoke**.
4. To confirm, click **Revoke**.

#### SQL

1. Run the following SQL command in a notebook or SQL query editor.

   ```sql
   REVOKE <privilege-type> ON METASTORE FROM <principal>;
   ```

   When you revoke privileges on a metastore, you do not include the metastore name, because the metastore that is attached to your workspace is assumed.
