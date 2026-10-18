---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_storage_credentials/06_Delete_a_storage_credential"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage storage credentials - Delete a storage credential

[← Change the owner of a storage credential](<05_Change_the_owner_of_a_storage_cred.md>) · [overview ↑](<_index.md>) · section 6/6 of [Manage storage credentials](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - This article describes administrative tasks for Unity Catalog storage credentials on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To delete (drop) a storage credential you must be its owner. To delete a storage credential, you can use Catalog Explorer or a SQL command.

### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **Credentials**.
3. Click the name of a storage credential to open the edit dialog.
4. Click the **Delete** button.

### SQL

Run the following command in a notebook or the Databricks SQL editor. Replace `<credential-name>` with the name of the credential. Portions of the command that are in square brackets are optional. By default, if the credential is used by an external location, it is not deleted.

`IF EXISTS` does not return an error if the credential does not exist.

`FORCE` deletes the credential even if external locations depend on it. Those external locations are no longer usable until you assign a new credential.

```sql
DROP STORAGE CREDENTIAL [IF EXISTS] <credential-name> [FORCE];
```

For more details, see [DROP CREDENTIAL](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-credential).
