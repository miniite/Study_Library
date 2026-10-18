---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/streaming/03_Control_access_to_streaming_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use standalone streaming tables - Control access to streaming tables

[← Refresh a streaming table](<02_Refresh_a_streaming_table.md>) · [Permanently delete records from a streaming table →](<04_Permanently_delete_records_from_a.md>) · section 3/5 of [Use standalone streaming tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Create, refresh, and monitor standalone streaming tables with `CREATE OR REFRESH STREAMING TABLE`, including Auto Loader ingestion and AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Streaming tables support rich access controls to support data-sharing while avoiding exposing potentially private data. A streaming table owner or a user with the `MANAGE` privilege can grant `SELECT` privileges to other users. Users with `SELECT` access to the streaming table do not require `SELECT` access to the tables referenced by the streaming table. This access control enables data sharing while controlling access to the underlying data.

You can also modify the owner of a streaming table.

### Grant privileges to a streaming table

To grant access to a streaming table, use the [GRANT statement](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-grant):

```sql
GRANT <privilege_type> ON <st_name> TO <principal>;
```

The `privilege_type` can be:

- `SELECT` - the user can `SELECT` the streaming table.
- `REFRESH` - the user can `REFRESH` the streaming table. Refreshes are run using the owner's permissions.

The following example creates a streaming table and grants select and refresh privileges to users:

```sql
CREATE OR REFRESH STREAMING TABLE st_name AS SELECT * FROM STREAM source_table;

-- Grant read-only access:
GRANT SELECT ON st_name TO read_only_user;

-- Grant read and refresh access:
GRANT SELECT ON st_name TO refresh_user;
GRANT REFRESH ON st_name TO refresh_user;
```

For more information about granting privileges on Unity Catalog securable objects, see [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>).

### Revoke privileges from a streaming table

To revoke access from a streaming table, use the [REVOKE statement](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-revoke):

```sql
REVOKE privilege_type ON <st_name> FROM principal;
```

When `SELECT` privileges on a source table are revoked from the streaming table owner or any other user who has been granted `MANAGE` or `SELECT` privileges on the streaming table, or the source table is dropped, the streaming table owner or user granted access is still able to query the streaming table. However, the following behavior occurs:

- The streaming table owner or others who have lost access to a streaming table can no longer `REFRESH` that streaming table, and the streaming table becomes stale over time.
- If automated with a schedule, the next scheduled `REFRESH` fails or is not run.

The following example revokes the `SELECT` privilege from `read_only_user`:

```sql
REVOKE SELECT ON st_name FROM read_only_user;
```

### Change the owner of a streaming table

A user with `MANAGE` permissions on a standalone streaming table can set a new owner through the Catalog Explorer. The new owner can be themselves or a service principal on which they have the **Service Principal User** role.

1. From your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open the Catalog Explorer.
2. Select the streaming table that you want to update.
3. In the right sidebar, under **About this streaming table**, find the **Owner**, and click ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) edit.

   Note

   If you get a message that tells you to update the owner by changing the **Run as** user in pipeline settings, then the streaming table is defined in a Lakeflow pipeline, not as a standalone table. The message includes a link to the pipeline settings, where you can change the **Run as** user.
4. Select a new owner for the streaming table.

   Owners automatically have `MANAGE` and `SELECT` privileges on streaming tables that they own. If you are setting a service principal as the owner for a streaming table that you own, and you do not explicitly have `SELECT` or `MANAGE` privileges on the streaming table, then this change would cause you to lose all access to the streaming table. In this case, you are prompted to explicitly provide those privileges.

   Select both **Grant MANAGE** and **Grant SELECT** privileges to provide those on **Save**.
5. Click **Save** to change the owner.

The owner of the streaming table is updated. All future updates are run using the new owner's identity.

### When the owner loses privileges to source tables

If you change the owner, and the new owner does not have access to the source tables (or `SELECT` privileges are revoked on the underlying source tables), users can still query the streaming table. However:

- They cannot `REFRESH` the streaming table.
- The next scheduled refresh of the streaming table fails.

Losing access to the source data prevents updates, but doesn't immediately invalidate the existing streaming table from being read.
