---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_storage_credentials/04_Grant_permissions_to_create_extern"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage storage credentials - Grant permissions to create external locations

[← Show grants on a storage credential](<03_Show_grants_on_a_storage_credentia.md>) · [Change the owner of a storage credential →](<05_Change_the_owner_of_a_storage_cred.md>) · section 4/6 of [Manage storage credentials](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - This article describes administrative tasks for Unity Catalog storage credentials on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To grant permission to create an external location using a storage credential, complete the following steps:

### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **Credentials**.
3. Click the name of a storage credential to open the details page.
4. Click **Permissions**.
5. To grant permission to users or groups, select each identity, then click **Grant**.
6. To revoke permissions from users or groups, select each identity, then click **Revoke**.

### SQL

Run the following command in a notebook or the SQL query editor:

```sql
GRANT CREATE EXTERNAL LOCATION ON STORAGE CREDENTIAL <storage-credential-name> TO <principal>;
```

Replace the placeholder values:

- `<principal>`: The email address of the account-level user or the name of the account level group to whom to grant the permission. If a group or username contains a space or `@` symbol, use back-ticks around it (not apostrophes). For example finance team.
- `<storage-credential-name>`: The name of a storage credential.
