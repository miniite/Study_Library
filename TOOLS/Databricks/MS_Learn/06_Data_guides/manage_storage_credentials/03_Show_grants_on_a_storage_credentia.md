---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_storage_credentials/03_Show_grants_on_a_storage_credentia"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage storage credentials - Show grants on a storage credential

[← Assign a storage credential to specific workspaces](<02_Assign_a_storage_credential_to_spe.md>) · [Grant permissions to create external locations →](<04_Grant_permissions_to_create_extern.md>) · section 3/6 of [Manage storage credentials](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - This article describes administrative tasks for Unity Catalog storage credentials on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To view the grants on a storage credential, you can use Catalog Explorer or a SQL command.

**Permissions required**: Metastore admin, storage credential owner, `MANAGE` on the storage credential, or `READ METADATA` on the storage credential.

### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **Credentials**.
3. Click the name of a storage credential.
4. Click **Permissions**.

### SQL

To show grants on a storage credential, use a command like the following. You can optionally filter the results to show only the grants for the specified principal.

```sql
SHOW GRANTS [<principal>] ON STORAGE CREDENTIAL <storage-credential-name>;
```

Replace the placeholder values:

- `<principal>`: The email address of the account-level user or the name of the account level group to whom to grant the permission. If a group or username contains a space or `@` symbol, use back-ticks around it (not apostrophes). For example finance team.
- `<storage-credential-name>`: The name of a storage credential.
