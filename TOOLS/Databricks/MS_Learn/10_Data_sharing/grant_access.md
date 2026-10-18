---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/grant_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/grant-access"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage access to OpenSharing data shares (for providers)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/grant-access)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Azure Databricks to grant data recipients access to securely shared data in OpenSharing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/grant-access](https://learn.microsoft.com/en-us/azure/databricks/opensharing/grant-access); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to grant a data recipient access to an OpenSharing share. It also explains how to view, update, and revoke access.

## Requirements

To share data with recipients:

- You must use an Azure Databricks workspace that has a Unity Catalog metastore attached.
- You must use a SQL warehouse or cluster that uses a Unity-Catalog-capable cluster access mode.
- Shares and recipients must already be defined.
- You must be one of the following:
  - Metastore admin.
  - User with delegated permissions or ownership on both the share and the recipient objects ((`USE SHARE` + `SET SHARE PERMISSION`) or share owner) AND (`USE RECIPIENT` or recipient owner).

## Grant recipient access to share

To grant share access to recipients, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or SQL commands in an Azure Databricks notebook or the Databricks SQL query editor.

**Permissions required**: One of the following:

- Metastore admin.
- Delegated permissions or ownership on both the share and the recipient objects ((`USE SHARE` + `SET SHARE PERMISSION`) or share owner) AND (`USE RECIPIENT` or recipient owner).

Important

As the share owner, you must have sufficient permissions on all assets in the share for recipients to access them. Object creators must grant you access to any new assets added to the schema. For a list of required permissions on each shared data asset, see [Requirements](<create_share/01_Requirements.md#requirements>).

### Catalog Explorer

To add recipients to a share, starting at the share v:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find and select the share.
4. Click **Add recipient**.
5. On the **Add recipient** dialog, start typing the recipient name or click the drop-down menu to select the recipients you want to add to the share.
6. Click **Add**.

To grant share access to a recipient, starting at the recipient:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click **Recipients** and select the recipient.
4. Click **Grant share**.
5. On the **Grant share** dialog, start typing the share name or click the drop-down menu to select the shares you want to grant.
6. Click **Grant**.

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
GRANT SELECT ON SHARE <share-name> TO RECIPIENT <recipient-name>;
```

`SELECT` is the only privilege that you can grant a recipient on a share.

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/). Replace `<share-name>` with the name of the share you want to grant to the recipient, and replace `<recipient-name>` with the recipient's name. `SELECT` is the only privilege that you can grant on a share.

```bash
databricks shares update-permissions <share-name> \
--json='{
  "changes": [
    {
      "principal": "<recipient-name>",
      "add": [
        "SELECT"
      ]
    }
  ]
}'
```

## Revoke recipient access to a share

To revoke a recipient's access to a share, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or the `REVOKE ON SHARE` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

**Permissions required**: Metastore admin, user with the `USE SHARE` privilege, or share object owner.

### Catalog Explorer

To revoke a recipient's access to a share, starting at the share:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find and select the share.
4. On the **Recipients** tab, find the recipient.
5. Click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu and select **Revoke**.
6. On the confirmation dialog, click **Revoke**.

To revoke a recipient's access to a share, starting at the recipient:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click **Recipients** and select the recipient.
4. On the **Shares** tab, find the share.
5. Click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu on the share row and select **Revoke**.
6. On the confirmation dialog, click **Revoke**.

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
REVOKE SELECT ON SHARE <share-name> FROM RECIPIENT <recipient-name>;
```

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/). Replace `<share-name>` with the name of the share you want to remove for the recipient, and replace `<recipient-name>` with the recipient's name. `SELECT` is the only privilege that you can remove for a recipient.

```bash
databricks shares update-permissions <share-name> \
--json='{
  "changes": [
    {
      "principal": "<recipient-name>",
      "remove": [
        "SELECT"
      ]
    }
  ]
}'
```

## View grants on a share or grants possessed by a recipient

To view the current grants on a share, you can use Catalog Explorer, the Databricks Unity Catalog CLI, or the `SHOW GRANTS ON SHARE` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

**Permissions required**: If you are viewing recipients granted access to a share, you must be a metastore admin, a user with the `USE SHARE` privilege, or the share object owner. If you are viewing shares granted to a recipient, you must be a metastore admin, a user with the `USE RECIPIENT` privilege, or the recipient object owner.

### Catalog Explorer

To view recipients with access to a share:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, find and select the share.
4. Go to the **Recipients** tab to view all recipients who have access to the share.

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
SHOW GRANT ON SHARE <share-name>;
```

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

```bash
databricks shares share-permissions <share-name>
```

To view the current share grants possessed by a recipient, you can use Catalog Explorer, the Databricks CLI, or the `SHOW GRANTS TO RECIPIENT` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

### Catalog Explorer

To view shares granted to a recipient:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared by me** tab, click **Recipients** and select the recipient.
4. Go to the **Shares** tab to view all shares that the recipient has access to.

### SQL

Run the following command in a notebook or the Databricks SQL query editor.

```sql
SHOW GRANTS TO RECIPIENT <recipient-name>;
```

### CLI

Run the following command using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

```bash
databricks recipients share-permissions <recipient-name>
```

## Additional resources

- [Access data shared with you using OpenSharing (for recipients)](<recipient/_index.md>)
- [Manage shares for OpenSharing](<manage_share/_index.md>)
- [Audit and monitor data sharing](<audit_logs.md>)
