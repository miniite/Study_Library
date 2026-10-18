---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/workday_data_connect/04_Step_3_Grant_permissions_and_query"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workday Data Connect catalog federation - Step 3: Grant permissions and query the catalog

[← Step 2: Create a foreign catalog](<03_Step_2_Create_a_foreign_catalog.md>) · [overview ↑](<_index.md>) · section 4/4 of [Workday Data Connect catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to use catalog federation to govern Workday Data Connect Iceberg tables in Unity Catalog and query them directly from Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect](https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you create the foreign catalog, users need the appropriate Unity Catalog permissions to access the federated tables:

- All users need `USE CATALOG` and `USE SCHEMA` permissions on the catalog and schema respectively.
- To read from a federated table, users need the `SELECT` permission.

For more information about Unity Catalog privileges and how to grant them, see [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

For example, run the following commands in a notebook or the Databricks SQL query editor:

```sql
GRANT USE CATALOG ON CATALOG <catalog-name> TO `<principal>`;
GRANT USE SCHEMA ON SCHEMA <catalog-name>.<schema-name> TO `<principal>`;
GRANT SELECT ON TABLE <catalog-name>.<schema-name>.<table-name> TO `<principal>`;
```

Users with these permissions can then query the federated tables using three-level namespace notation:

```sql
SELECT * FROM <catalog-name>.<schema-name>.<table-name>;
```

## Namespace mapping

Unity Catalog mirrors the Workday Data Connect object hierarchy as follows:

| Workday Data Connect object | Unity Catalog object |
| --- | --- |
| Catalog | Foreign catalog |
| Namespace | Schema |
| Table | Foreign table |

Workday Data Connect exposes flat, three-level names that map one-to-one to the Unity Catalog `catalog.schema.table` hierarchy. There's no additional namespace nesting.

## Limitations

Workday Data Connect catalog federation has the following limitations:

- The connector can access only Iceberg tables shared through the Workday Data Connect catalog.
- Schema and table names follow standard Unity Catalog naming limitations. Azure Databricks does not support names that contain a period (`.`), space (), or forward slash (`/`). See  [Securable object naming requirements](<../../27_Unity_Catalog/requirements.md#naming-requirements>).
