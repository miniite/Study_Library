---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations/01_Describe_an_external_location_Show"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations - Describe an external location + Show grants on an external location

[← overview](<_index.md>) · [Grant permissions on an external location →](<02_Grant_permissions_on_an_external_l.md>) · section 1/13 of [Manage external locations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/13)** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Describe an external location

To see the properties of an external location, including permissions and workspace access, you can use Catalog Explorer or a SQL command.

**Permissions required**: Metastore admin, external location owner, `MANAGE` on the external location, or `READ METADATA` on the external location.

### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **External Locations**.
3. Click the name of an external location to view its properties.

### SQL

Run the following command in a notebook or the Databricks SQL editor. Replace `<location-name>` with the name of the external location.

```sql
DESCRIBE EXTERNAL LOCATION <location-name>;
```

To view the grants on an external location, you can use Catalog Explorer or a SQL command.

**Permissions required**: Metastore admin, external location owner, `MANAGE` on the external location, or `READ METADATA` on the external location.

### Catalog Explorer

1. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click **Connect** > **External Locations**.
3. Click the name of an external location.
4. Click **Permissions**.

### SQL

To show grants on an external location, use a command like the following. You can optionally filter the results to show only the grants for the specified principal.

```sql
SHOW GRANTS [<principal>] ON EXTERNAL LOCATION <location-name>;
```

Replace the placeholder values:

- `<location-name>`: The name of the external location that authorizes reading from and writing to the storage container or bucket in your cloud tenant.
- `<principal>`: The email address of an account-level user or the name of an account-level group. If a group or username contains a space or `@` symbol, use back-ticks (`` ` ` ``) around it, not apostrophes.
