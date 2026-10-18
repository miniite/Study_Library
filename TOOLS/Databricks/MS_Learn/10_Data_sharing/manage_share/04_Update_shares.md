---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_share/04_Update_shares"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage shares for OpenSharing - Update shares

[← View the recipients who have permissions on a share](<03_View_the_recipients_who_have_permi.md>) · [Delete shares →](<05_Delete_shares.md>) · section 4/5 of [Manage shares for OpenSharing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Manage OpenSharing shares in Azure Databricks. View shares and share details, review recipient permissions, update share contents, and delete shares.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-share); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Check that you meet the [requirements](<../create_share/01_Requirements.md#requirements>) before making updates to a share.

You can update a share in the following ways:

- Rename a share.
- Remove tables, views, volumes, and schemas from a share.
- Add or update a comment on a share.
- Rename a table's alias (the table name displayed to the recipient).
- Enable or disable access to a table's history data, allowing recipients to perform time travel queries or streaming reads of the table.
- Add, update, or remove partition definitions.
- Change the share owner.

To make these updates to shares, use Catalog Explorer, the Databricks Unity Catalog CLI, or SQL commands in an Azure Databricks notebook or the Databricks SQL query editor. However, you cannot use Catalog Explorer to rename the share.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, from the **Quick access** page, click the **OpenSharing >** button.
3. On the **Shared by me** tab, find the share you want to update and click its name.

On the share details page, do the following:

- Click the ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) edit icon next to the Owner or Comment field to update these values.
- Click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) button in an asset row to remove it.
- Click **Manage assets > Edit assets** to update all other properties:
  - To remove an asset, clear the checkbox next to the asset.
  - To add, update, or remove partition definitions, click **Advanced options**.

### SQL

Run the following commands in a notebook or the Databricks SQL editor.

Rename a share:

```sql
ALTER SHARE <share-name> RENAME TO <new-share-name>;
```

Remove tables from a share:

```sql
ALTER SHARE share_name REMOVE TABLE <table-name>;
```

Remove volumes from a share:

```sql
ALTER SHARE share_name REMOVE VOLUME <volume-name>;
```

Add or update a comment on a share:

```sql
COMMENT ON SHARE <share-name> IS '<comment>';
```

Add or modify partitions for a table in a share:

```sql
ALTER SHARE <share-name> ADD TABLE <table-name> PARTITION(<clause>);
```

Change share owner:

```sql
ALTER SHARE <share-name> OWNER TO <principal>

-- Principal must be an account-level user email address or group name.
```

Enable history sharing for a table:

```sql
ALTER SHARE <share-name> ADD TABLE <table-name> WITH HISTORY;
```

For details about `ALTER SHARE` parameters, see [ALTER SHARE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-share).

### CLI

Run the following commands using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

Rename a share:

```bash
databricks shares update <share-name> --name <new-share-name>
```

Remove tables from a share:

```bash
databricks shares update <share-name> \
  --json '{
    "updates": [
      {
        "action": "REMOVE",
        "data_object": {
          "name": "<table-full-name>",
          "data_object_type": "TABLE",
          "shared_as": "<table-alias>"
        }
      }
    ]
  }'
```

Remove volumes from a share (using Databricks CLI 0.210 or above):

```bash
databricks shares update <share-name> \
  --json '{
    "updates": [
      {
        "action": "REMOVE",
        "data_object": {
          "name": "<volume-full-name>",
          "data_object_type": "VOLUME",
          "string_shared_as": "<volume-alias>"
        }
      }
    ]
  }'
```

Note

Use the `name` property if there is no alias for the volume. Use `string_shared_as` if there is an alias.

Add or update a comment on a share:

```bash
databricks shares update <share-name> --comment '<comment>'
```

Change share owner:

```bash
databricks  shares update <share-name> --owner '<principal>'
```

Principal must be an account-level user email address or group name.

### Considerations when updating share owner

Who the share owner is affects how authorization and security features, such as ABAC policies, are evaluated. Transferring share ownership to an over-privileged user allows recipients to have over-privileged access if you have a table or schema secured by ABAC policies.
