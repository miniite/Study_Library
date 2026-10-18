---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/onelake/03_Access_unstructured_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/onelake"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable OneLake catalog federation - Access unstructured data

[← Set up catalog federation](<02_Set_up_catalog_federation.md>) · [overview ↑](<_index.md>) · section 3/3 of [Enable OneLake catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to enable OneLake federation to directly access Lakehouse and Warehouse data. Enable Unity Catalog to govern tables stored in OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/onelake](https://learn.microsoft.com/en-us/azure/databricks/query-federation/onelake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

OneLake federation supports read-only access to unstructured data stored in the `/Files` folder of a Lakehouse. This is achieved through Unity Catalog [volumes](<../volumes/_index.md>).

When you create a foreign catalog with `create_volume_for_lakehouse_files` set to `true` (the default), a volume is automatically created under the `onelake-folders` schema. This volume points to the `/Files` folder of the Lakehouse and provides read-only access to files stored there.

You can browse and read files using the volume path:

```sql
LIST '/Volumes/<catalog-name>/onelake-folders/files/';
```

```python
df = spark.read.format("binaryFile").load("/Volumes/<catalog-name>/onelake-folders/files/")
```

You can also query structured files directly:

```sql
SELECT * FROM parquet.`/Volumes/<catalog-name>/onelake-folders/files/table.parquet`
```

## Grant permissions on federated tables

After setting up catalog federation, users must have the appropriate Unity Catalog permissions to access federated tables:

- All users need `USE CATALOG` and `USE SCHEMA` permissions on the catalog and schema respectively.
- To read from the federated table, users need the `SELECT` permission.

For more information about Unity Catalog privileges and how to grant them, see [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

## Query OneLake data

After the setup is complete, you can find and query OneLake data in Unity Catalog.

### Browse the catalog

1. In your Databricks workspace, navigate to **Catalog Explorer**.
2. Locate the catalog you created (for example, `fabric_sales`).
3. Expand the catalog to see the synchronized schemas and tables from the Fabric Lakehouse or Warehouse.

### Run queries

Use the three-part naming convention (`catalog.schema.table`) in Databricks SQL or notebooks:

```sql
SELECT COUNT(*)
FROM fabric_sales.silver.customer_details;
```

```sql
SELECT
  customer_id,
  customer_name,
  total_purchases
FROM fabric_sales.silver.customer_details
WHERE total_purchases > 1000
ORDER BY total_purchases DESC
LIMIT 10;
```

## Limitations

OneLake federation has the following limitations:

- Read-only access: Only SELECT queries are supported. Write operations are not available.
- Authentication: Azure Managed Identity and Azure service principal are the supported authentication methods.
- Supported data items: Only Fabric Lakehouse and Warehouse items are supported.
- Compute requirements: Dedicated access mode is not supported.
- Complex datatypes (arrays, maps, structs) are not supported.
- Materialized views and views are not supported.
- You cannot update connection options (such as `workspace`) after creating the connection.
- Tables with columns that differ only in case (for example, `id` and `ID`) are not supported.
