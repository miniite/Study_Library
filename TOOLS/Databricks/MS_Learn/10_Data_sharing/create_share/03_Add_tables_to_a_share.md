---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/create_share/03_Add_tables_to_a_share"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create shares for OpenSharing - Add tables to a share

[← Create a share object](<02_Create_a_share_object.md>) · [Specify table partitions to share →](<04_Specify_table_partitions_to_share.md>) · section 3/22 of [Create shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/22)** - Create OpenSharing shares in Azure Databricks to securely share tables, streaming tables, views, materialized views, metric views, volumes, models, and notebooks with recipients inside or outside your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/create-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Check that you meet the [requirements](<01_Requirements.md#requirements>) before adding tables to a share.

If you are a workspace admin and you inherited the `USE SCHEMA` and `USE CATALOG` permissions on the schema and catalog that contain the table from the workspace admin group, then you cannot add the table to a share. You must first grant yourself the `USE SCHEMA` and `USE CATALOG` permissions on the schema and catalog.

Note

Table comments, column comments, and [primary key constraints](<../../21_Tables/constraints.md>) are included in shares that are shared with a recipient using Databricks-to-Databricks sharing on or after July 25, 2024. If you want to start sharing comments and constraints through a share that was shared with a recipient before the release date, you must revoke and re-grant recipient access to trigger comment and constraint sharing.

To add tables to a share, use Catalog Explorer, the Databricks Unity Catalog CLI, or SQL commands in an Azure Databricks notebook or the Databricks SQL query editor.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find the share you want to add a table to and click its name.
   You can add tables with [row tracking](<../../21_Tables/row_tracking.md>) enabled. Recipients can query the row tracking columns.
4. Click **Manage assets > Edit assets**.
5. On the **Edit assets** page, select either an entire schema (database) or individual tables.

   - To select a table, first select the catalog, then the schema that contains the table, then the table itself.

     You can search for tables by name, column name, or comment using workspace search. See [Search for workspace objects](<../../05_Workspace_UI/search/_index.md>).
   - To select a schema, first select the catalog and then the schema.

     For detailed information about sharing schemas, see [Add schemas to a share](#schemas).
6. **History**: Share the table history to allow recipients to perform time travel queries, read the table with Spark Structured Streaming, or run [transactions](<../../21_Tables/transactions/_index.md>). For Databricks-to-Databricks shares, the table's Delta log is also shared to improve performance. See [Improve table read performance with history sharing](<../share_data_databricks.md#share-history>). History sharing requires Databricks Runtime 12.2 LTS or above.

   Note

   If you also want your customers to be able to query a table's change data feed (CDF) using the [table\_changes() function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/table_changes), you must [enable CDF on the table](<../../21_Tables/change_data_feed/_index.md>) before you share it `WITH HISTORY`.
7. (Optional) Click ![Speech bubble plus icon.](<../../_media/speechbubbleplusicon_77e838_a12ba1.svg>) under the **Alias** or **Partition** columns to add an alias or partition. Alias and partitions are not available if you select an entire schema. Table history is included by default if you select an entire schema.

   - **Alias**: An alternate table name to make the table name more readable. The alias is the table name that the recipient sees and must use in queries. Recipients cannot use the actual table name if an alias is specified.
   - **Partition**: Share only part of the table. For example, `(column = 'value')`. See [Specify table partitions to share](#partitions) and [Use recipient properties to do partition filtering](#properties).
8. Click **Save**.

### SQL

Run the following command in a notebook or the Databricks SQL query editor to add a table:

```sql
ALTER SHARE <share-name> ADD TABLE <catalog-name>.<schema-name>.<table-name>  [COMMENT "<comment>"]
   [PARTITION(<clause>)] [AS <alias>]
   [WITH HISTORY | WITHOUT HISTORY];
```

Run the following to add an entire schema. The `ADD SCHEMA` command requires a SQL warehouse or compute running Databricks Runtime 13.3 LTS or above. For detailed information about sharing schemas, see [Add schemas to a share](#schemas).

```sql
ALTER SHARE <share-name> ADD SCHEMA <catalog-name>.<schema-name>
[COMMENT "<comment>"];
```

Options include the following. `PARTITION` and `AS <alias>` are not available if you select an entire schema.

- `PARTITION(<clause>)`: If you want to share only part of the table, you can specify a partition. For example, `(column = 'value')` See [Specify table partitions to share](#partitions) and [Use recipient properties to do partition filtering](#properties).
- `AS <alias>`: An alternate table name, or **Alias** to make the table name more readable. The alias is the table name that the recipient sees and must use in queries. Recipients cannot use the actual table name if an alias is specified. Use the format `<schema-name>.<table-name>`.
- `WITH HISTORY` or `WITHOUT HISTORY`: When `WITH HISTORY` is specified, share the table with full history, allowing recipients to perform time travel queries, streaming reads, and run [transactions](<../../21_Tables/transactions/_index.md>). For Databricks-to-Databricks shares, history sharing also shares the table's Delta log to improve performance. The default behavior for table sharing is `WITH HISTORY` if your compute is running Databricks Runtime 16.2 or above and `WITHOUT HISTORY` for earlier Databricks Runtime versions. For schema sharing, the default is `WITH HISTORY` regardless of Databricks Runtime version. `WITH HISTORY` and `WITHOUT HISTORY` require Databricks Runtime 12.2 LTS or above. See also [Improve table read performance with history sharing](<../share_data_databricks.md#share-history>).

  Note

  If, in addition to doing time travel queries and streaming reads, you want your recipients to query a table's change data feed (CDF) using the [table\_changes() function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/table_changes), you must [enable CDF on the table](<../../21_Tables/change_data_feed/_index.md>) before you share it `WITH HISTORY`.

For more information about `ALTER SHARE` options, see [ALTER SHARE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-share).

### CLI

To add a table, run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

```bash
databricks shares update <share-name> \
  --json '{
    "updates": [
      {
        "action": "ADD",
        "data_object": {
          "name": "<table-full-name>",
          "data_object_type": "TABLE",
          "shared_as": "<table-alias>"
        }
      }
    ]
  }'
```

To add a schema, run the following Databricks CLI command:

```bash
databricks shares update <share-name> \
  --json '{
    "updates": [
      {
        "action": "ADD",
        "data_object": {
          "name": "<schema-full-name>",
          "data_object_type": "SCHEMA"
        }
      }
    ]
  }'
```

Note

For tables, and only tables, you can omit `"data_object_type"`.

To learn about the options listed in this example, view the instructions on the SQL tab.

To learn about additional parameters, run `databricks shares update --help` or see [PATCH /api/2.1/unity-catalog/shares/](https://docs.databricks.com/api/workspace/shares/update) in the REST API reference.

For information about removing tables from a share, see [Update shares](<../manage_share/_index.md>).

### Cloud token eligibility

Azure Databricks uses cloud tokens (temporary, path-scoped cloud credentials) to give recipients direct read access to shared Delta table files. In the Databricks-to-Open sharing protocol, this is also called *directory-based access mode*. Views, materialized views, foreign tables (except foreign Delta and foreign Iceberg tables), streaming tables, volumes, notebooks, Python UDFs, and AI models are not supported. Which tables qualify depends on the sharing protocol.

**Databricks-to-Databricks sharing**: Cloud tokens are used when all of the following are true:

- The table is shared `WITH HISTORY` (full history from the beginning).
- The table is shared without a partition filter.

**Databricks-to-Open sharing**: Cloud tokens (directory-based access mode) are used when all of the following are true:

- The shared object is a *managed or external Delta table*.
- The table is shared `WITH HISTORY` (full history from the beginning).
- The table is shared without a partition filter.
- The table is not a CCv2 table.
- The table does not use default storage.

Pre-signed URL access doesn't support managed or external Delta tables stored in OneLake. Recipient queries that use pre-signed URLs fail with a `DS_INVALID_AZURE_PATH` error. To share these tables, share them `WITH HISTORY` and without a partition filter so that recipients read them using cloud tokens. Databricks-to-Open sharing recipients must also use a client that supports directory-based access.

For Databricks-to-Databricks shares, cloud tokens are exchanged directly between Unity Catalog metastores without long-lived bearer tokens, resulting in performance comparable to direct source table access. For Databricks-to-Open sharing, the OpenSharing server includes the table's cloud storage location and `accessModes: ["url", "dir"]` in list and metadata responses. Open recipients can call the [Generate Temporary Table Credentials](https://github.com/delta-io/delta-sharing/blob/main/PROTOCOL.md#generate-temporary-table-credential) endpoint to obtain credentials and read directly from cloud storage.

Important

When cloud token access is used, recipients receive credentials scoped to the root directory of the shared Delta table. This grants read access to both the data files and the Delta log. The Delta log contains the commit history for each table version, information about the committer, and deleted data that has not been vacuumed.
