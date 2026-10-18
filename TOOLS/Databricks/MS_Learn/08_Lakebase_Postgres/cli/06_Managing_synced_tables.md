---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/cli/06_Managing_synced_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with the Databricks CLI for Lakebase - Managing synced tables

[← Managing roles](<05_Managing_roles.md>) · [Understanding key concepts →](<07_Understanding_key_concepts.md>) · section 6/7 of [Get started with the Databricks CLI for Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Get started with the Databricks CLI to manage Lakebase Postgres projects, branches, and computes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Synced tables replicate Unity Catalog data into your Lakebase database for low-latency operational reads. Use `create-synced-table` with a `{catalog}.{schema}.{table}` ID:

```bash
databricks postgres create-synced-table my-catalog.sales.orders \
  --json '{
    "spec": {
      "source_table_full_name": "main.sales.orders",
      "branch": "projects/my-project/branches/production",
      "primary_key_columns": ["order_id"],
      "scheduling_policy": "SNAPSHOT",
      "postgres_database": "databricks_postgres",
      "create_database_objects_if_missing": true
    }
  }'
```

The synced table ID becomes both the Unity Catalog entity name and identifies the Postgres table. Get status and delete a synced table with the same ID format:

```bash
# Check status
databricks postgres get-synced-table "synced_tables/my-catalog.sales.orders"

# Delete
databricks postgres delete-synced-table "synced_tables/my-catalog.sales.orders"
```

`create-synced-table` and `create-catalog` are long-running operations. By default, the CLI waits for completion. Use `--no-wait` to return immediately or `--timeout` to set a custom wait duration. See [Long-running operations](#long-running-operations).

For detailed guidance on sync modes, data type mapping, and capacity planning, see [Serve lakehouse data with synced tables](<../sync_tables/_index.md>).
