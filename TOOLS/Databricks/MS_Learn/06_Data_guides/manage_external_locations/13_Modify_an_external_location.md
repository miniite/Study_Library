---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_external_locations/13_Modify_an_external_location"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage external locations - Modify an external location

[← Create an external location without file events](<12_Create_an_external_location_withou.md>) · [overview ↑](<_index.md>) · section 13/13 of [Manage external locations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/13)** - This article describes administration tasks for Unity Catalog external locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-external-locations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An external location's owner or a user with the `MANAGE` privilege can rename, change the URI, and change the storage credential of the external location.

To rename an external location, do the following:

Run the following command in a notebook or the Databricks SQL editor. Replace the placeholder values:

- `<location-name>`: The name of the location.
- `<new-location-name>`: A new name for the location.

```sql
ALTER EXTERNAL LOCATION <location-name> RENAME TO <new-location-name>;
```

To change the URI that an external location points to in your cloud tenant, do the following:

Run the following command in a notebook or the Databricks SQL editor. Replace the placeholder values:

- `<location-name>`: The name of the external location.
- `<url>`: The new storage URL the location should authorize access to in your cloud tenant.

```sql
ALTER EXTERNAL LOCATION location_name SET URL '<url>' [FORCE];
```

The `FORCE` option changes the URL even if external tables depend upon the external location.

To change the storage credential that an external location uses, do the following:

Run the following command in a notebook or the Databricks SQL editor. Replace the placeholder values:

- `<location-name>`: The name of the external location.
- `<credential-name>`: The name of the storage credential that grants access to the location's URL in your cloud tenant.

```sql
ALTER EXTERNAL LOCATION <location-name> SET STORAGE CREDENTIAL <credential-name>;
```

## Delete an external location

To delete (drop) an external location you must be its owner or have the `MANAGE` privilege on the external location. To delete an external location, do the following:

Run the following command in a notebook or the Databricks SQL editor. Items in square brackets are optional. Replace `<location-name>` with the name of the external location.

```sql
DROP EXTERNAL LOCATION [IF EXISTS] <location-name>;
```
