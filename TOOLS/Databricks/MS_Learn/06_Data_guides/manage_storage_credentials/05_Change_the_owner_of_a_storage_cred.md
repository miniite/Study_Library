---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_storage_credentials/05_Change_the_owner_of_a_storage_cred"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage storage credentials - Change the owner of a storage credential

[← Grant permissions to create external locations](<04_Grant_permissions_to_create_extern.md>) · [Delete a storage credential →](<06_Delete_a_storage_credential.md>) · section 5/6 of [Manage storage credentials](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - This article describes administrative tasks for Unity Catalog storage credentials on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A storage credential's creator is its initial owner. To change the owner to a different account-level user or group, you can use Catalog Explorer or a SQL command.

### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **Credentials**.
3. Click the name of a storage credential.
4. Click ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) next to **Owner**.
5. Type to search for a principal and select it.
6. Click **Save**.

### SQL

Run the following command in a notebook or the Databricks SQL editor. Replace the placeholder values:

- `<credential-name>`: The name of the credential.
- `<principal>`: The email address of an account-level user or the name of an account-level group.

```sql
ALTER STORAGE CREDENTIAL <credential-name> OWNER TO <principal>;
```

## Mark a storage credential as read-only

If you want users to have read-only access to all data that a storage credential manages, you can use Catalog Explorer to mark the storage credential as read-only.

Making a storage credential read-only also makes any storage that uses that credential read-only.

You can mark storage credentials as read-only when you create them.

You can also use Catalog Explorer to change read-only status after creating a storage credential:

1. In Catalog Explorer, find the storage credential, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu on the object row, and select **Edit**.
2. In the edit dialog, select the **Read-only** option.

## Rename a storage credential

To rename a storage credential, you can use Catalog Explorer or a SQL command.

### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **Credentials**.
3. Click the name of a storage credential to open the edit dialog.
4. Rename the storage credential and save it.

### SQL

Run the following command in a notebook or the Databricks SQL editor. Replace the placeholder values:

- `<credential-name>`: The name of the credential.
- `<new-credential-name>`: A new name for the credential.

```sql
ALTER STORAGE CREDENTIAL <credential-name> RENAME TO <new-credential-name>;
```
