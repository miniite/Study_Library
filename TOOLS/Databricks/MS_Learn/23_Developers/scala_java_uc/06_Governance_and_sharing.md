---
id: "TOOLS/Databricks/MS_Learn/23_Developers/scala_java_uc/06_Governance_and_sharing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Scala and Java user-defined functions (UDFs) in Unity Catalog - Governance and sharing

[← Access a Unity Catalog secret from a Scala UDF](<05_Access_a_Unity_Catalog_secret_from.md>) · [Performance optimization →](<07_Performance_optimization.md>) · section 6/8 of [Scala and Java user-defined functions (UDFs) in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Create, register, and govern Scala and Java UDFs in Unity Catalog on Azure Databricks, including building JAR files, registering functions, and managing permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc](https://learn.microsoft.com/en-us/azure/databricks/udf/scala-java-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Unity Catalog permissions to control who can run your UDF and to make it discoverable across your organization.

### Grant permissions

Use Catalog Explorer or SQL to grant the necessary permissions for other users to run your UDFs.

#### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the catalog, then select the schema that contains your function.
3. Click the function name.
4. In the **Permissions** tab, click **Grant**.
5. Select the principals you want to grant access to, and select the `EXECUTE` permission.
6. Click **Confirm**.

#### SQL

Run the following command in a notebook or the Databricks SQL editor to grant `EXECUTE` permissions to a user or group.

```sql
-- Grant to a specific user
GRANT EXECUTE ON FUNCTION my_catalog.my_schema.add_one TO `user@example.com`;

-- Grant to a group
GRANT EXECUTE ON FUNCTION my_catalog.my_schema.add_one TO `data-engineers`;
```

### Revoke permissions

Use Catalog Explorer or SQL to revoke permissions from other users.

#### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Select the catalog, then select the schema that contains your function.
3. Click the function name.
4. In the **Permissions** tab, select the checkbox next to the principal you want to revoke access from. Click **Revoke**.
5. In the notification, click **Revoke**.

#### SQL

Run the following command in a notebook or the Databricks SQL editor to revoke `EXECUTE` permissions from a user or group.

```sql
-- Revoke from specific user
REVOKE EXECUTE ON FUNCTION my_catalog.my_schema.add_one FROM `user@example.com`;

-- Revoke from a group
REVOKE EXECUTE ON FUNCTION my_catalog.my_schema.add_one FROM `data-engineers`;
```

### Discover UDFs

To find UDFs managed in Unity Catalog, query the [`information_schema.routines`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/information-schema/routines) table, replacing the `my_catalog` and `my_schema` values:

```sql
SELECT
  routine_catalog,
  routine_schema,
  routine_name,
  routine_definition,
  created
FROM system.information_schema.routines
WHERE routine_catalog = 'my_catalog'
  AND routine_schema = 'my_schema';
```

## Update your UDF

To update an existing Unity Catalog UDF with new code:

1. Make changes to your code locally.
2. Rebuild the JAR with a new version number.
   - Scala: `sbt clean assembly` (for example, `my-udf-assembly-0.2.0-SNAPSHOT.jar`)
   - Java: `mvn clean package` (for example, `my-udf-2.0-SNAPSHOT.jar`)
3. Upload the new JAR to the Unity Catalog volume.
4. Use `CREATE OR REPLACE FUNCTION` with the same function name to update the UDF. Verify that you reference the latest JAR in your `java_dependencies`.

Azure Databricks uses the new code on the next invocation. You don't need to restart your cluster.
