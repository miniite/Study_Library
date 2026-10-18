---
id: "TOOLS/Databricks/MS_Learn/21_Tables/convert_to_managed/05_Path_based_redirect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Convert external or foreign Delta Lake tables to Unity Catalog managed tables - Path-based redirect

[← Convert to a managed table](<04_Convert_to_a_managed_table.md>) · [Troubleshooting conversion failures →](<06_Troubleshooting_conversion_failure.md>) · section 5/9 of [Convert external or foreign Delta Lake tables to Unity Catalog managed tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Convert external or foreign Delta Lake tables to Unity Catalog managed tables with minimal downtime in Azure Databricks using `ALTER TABLE SET MANAGED`.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed](https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Databricks Runtime 18.1 and above, after you convert an external table to a Unity Catalog managed table, path-based reads and writes to the previous external location automatically redirect to the new managed location. A path-based read is code such as `` SELECT * FROM delta.`/path/to/my_table` ``. Path-based redirect reduces the time and effort required to migrate to managed tables by allowing legacy code that uses storage paths to continue working without refactoring.

Foreign table conversions don't redirect path-based access.

For low latency use cases, Azure Databricks recommends that you migrate path-based access to name-based access. Path-based redirect adds several hundred milliseconds of overhead for each path-based read or write, and requires that old Delta logs remain active in your Unity Catalog external location. Name-based reads and writes do not have additional performance overhead. See [Migrate path-based code to name-based](#migrate-name).

### Migrate path-based code to name-based

If you decide not to use path-based redirect, you can migrate legacy code. To migrate, replace path-based references with name-based references.

The following code example contains a path-based table reference to files:

```sql
SELECT * FROM delta.`/path/to/customers_table`;
```

Replace the path-based reference with a name-based reference to an external table, as in the following code:

```sql
SELECT * FROM catalog_name.schema_name.customers_table;
```

### Streaming behavior

Streaming with path-based redirect supports reads and writes in the following Databricks Runtime versions:

- Reads are supported in Databricks Runtime 18.1 and above.
- Writes are supported in Databricks Runtime 18.2 and above.

After conversion, you must restart all streaming jobs to avoid reading from or writing to the previous table location.

Path-based streaming reads and writes fail and stop on the next checkpoint with a migration message:

- For reads, the stream raises an error: `DELTA_STREAMING_INTERRUPTED_BY_MANAGED_TABLE_CONVERSION: The table at <path> has been converted to a Unity Catalog managed table. The stream has been stopped to ensure data consistency. Restart the stream and it will automatically resume from the last committed offset using the converted table`.
- For writes, the first micro-batch after the conversion raises an error: `Operation not allowed: STREAMING WRITE cannot be performed on a table with redirect feature. The no redirect rules are not satisfied []`.

To resolve errors, restart streams with the same configurations. Path-based access automatically redirects to the managed table.

For path-based redirect limitations, see [Limitations](#known-limitations).
