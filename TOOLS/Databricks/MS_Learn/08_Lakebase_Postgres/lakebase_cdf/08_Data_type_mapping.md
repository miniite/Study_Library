---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_cdf/08_Data_type_mapping"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Change Data Feed - Data type mapping

[← Build downstream pipelines](<07_Build_downstream_pipelines.md>) · [Limitations and troubleshooting →](<09_Limitations_and_troubleshooting.md>) · section 8/9 of [Lakebase Change Data Feed](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Store row-level changes from your Lakebase Postgres tables as Unity Catalog managed Delta tables with Lakebase Change Data Feed (CDF)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

CDF supports most standard PostgreSQL primitive types. Types without a direct Delta equivalent are stored as STRING.

| PostgreSQL type | Azure Databricks Delta type | Notes |
| --- | --- | --- |
| BOOLEAN | BOOLEAN |  |
| INT, SMALLINT, BIGINT | INT, SMALLINT, BIGINT |  |
| TEXT, VARCHAR, CHAR | STRING |  |
| JSONB | STRING | Stored as a JSON string. |
| ENUM | STRING | Stored as the enum label. |
| NUMERIC / DECIMAL | DECIMAL or STRING | Uses source precision/scale when possible. Performs lossless rescaling for incompatible precision/scale values. Falls back to STRING when precision exceeds 38 or when precision/scale are undefined (unbounded NUMERIC). All NUMERIC/DECIMAL columns are nullable because NaN values are mapped to NULL. See [PostgreSQL numeric types](https://www.postgresql.org/docs/current/datatype-numeric.html). |
| DATE | DATE |  |
| TIMESTAMP | TIMESTAMP\_NTZ |  |
| TIMESTAMPTZ | TIMESTAMP |  |
| FLOAT, DOUBLE | FLOAT, DOUBLE |  |

**Types stored as STRING:**

- **Geography/Geometry (PostGIS):** Types from the PostGIS extension (for example, `geometry`, `geography`).
- **Vector (pgvector):** The `vector` type from the pgvector extension.
- **Composite/struct types:** Custom types defined with `CREATE TYPE ... AS (field_name type, ...)`. These are row-like types with named fields.
- **Map:** Map-like key-value types such as **hstore** (from the `hstore` extension). Postgres has no built-in map type. `hstore` is the common way to store key-value pairs in a column.

## Managing schema changes

- **Renaming a table** in Postgres (for example, `ALTER TABLE users RENAME TO customers`) lets the feed continue. The destination Delta table name does not change — it stays `lb_users_history`.
- **Schema changes** (adding a column, dropping a column, or changing a column's data type) trigger a re-snapshot of the affected table. CDF re-reads the entire table from Postgres and rewrites it to the destination Delta table.

## Disable Lakebase CDF

Disabling CDF stops the feed for all Lakebase schemas in the project.

1. In your Azure Databricks workspace, open **Lakebase Postgres** from the app switcher (top right).
2. Select your Lakebase project and the branch where you configured CDF.
3. Open **Branch overview** by clicking the branch name in the top breadcrumb, then click the **Lakebase CDF** tab.
4. Click **Disable**. In the confirmation dialog, review the warning that changes will stop flowing to Delta tables, then click **Disable** again to confirm.

Disabling CDF does not restart your compute.

**API:** To disable or delete a feed configuration programmatically, see [Change Data Feed](<../api_usage/_index.md>) in the Lakebase API guide.
