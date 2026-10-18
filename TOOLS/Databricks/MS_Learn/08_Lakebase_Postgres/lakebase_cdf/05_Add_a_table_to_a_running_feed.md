---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_cdf/05_Add_a_table_to_a_running_feed"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Change Data Feed - Add a table to a running feed

[← Set up Lakebase CDF](<04_Set_up_Lakebase_CDF.md>) · [Destination table schema →](<06_Destination_table_schema.md>) · section 5/9 of [Lakebase Change Data Feed](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Store row-level changes from your Lakebase Postgres tables as Unity Catalog managed Delta tables with Lakebase Change Data Feed (CDF)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Because CDF is scoped to a schema, you do not reconfigure the feed to capture a new table. When you add a table to a schema that already has an active feed, CDF includes it automatically. To add a table:

1. Create the table in the source schema, or use an existing one.
2. Set replica identity full on it: `ALTER TABLE <table_name> REPLICA IDENTITY FULL;`. See [Step 1: Set replica identity full](#step-1-set-replica-identity-full).
3. Make sure the table has at least one row. A table is only synced if it contains data.

The table then appears in the destination as `lb_<table_name>_history` with no further action. Track its progress on the **Tables** sub-tab of the **Lakebase CDF** tab, or by running `SELECT * FROM wal2delta.tables;`.

Warning

Do not click **Start** again to add a table. A schema can have only one feed. If you reopen the **Start** dialog for a schema that already has one, its tables show a **Conflict** status, warning that tables with naming conflicts are included with a number suffix. The **Start** dialog is for configuring a feed on a schema that does not already have one, not for adding tables to a running feed. Tables you add to a configured schema are captured automatically.
