---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_storage_credentials/01_List_storage_credentials"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage storage credentials - List storage credentials

[← overview](<_index.md>) · [Assign a storage credential to specific workspaces →](<02_Assign_a_storage_credential_to_spe.md>) · section 1/6 of [Manage storage credentials](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - This article describes administrative tasks for Unity Catalog storage credentials on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To view the list of all storage credentials in a metastore, you can use Catalog Explorer or a SQL command.

### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **Credentials**.
3. Sort the credentials by **Purpose** (STORAGE or SERVICE).

### SQL

Run the following command in a notebook or the Databricks SQL editor.

```sql
SHOW STORAGE CREDENTIALS;
```

## View a storage credential

To view the properties of a storage credential, you can use Catalog Explorer or a SQL command.

**Permissions required**: Metastore admin, storage credential owner, `MANAGE` on the storage credential, or `READ METADATA` on the storage credential.

### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **Credentials**.
3. Click the name of a storage credential to see its properties.

### SQL

Run the following command in a notebook or the Databricks SQL editor. Replace `<credential-name>` with the name of the credential.

```sql
DESCRIBE STORAGE CREDENTIAL <credential-name>;
```
