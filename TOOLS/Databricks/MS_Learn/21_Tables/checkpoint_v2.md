---
id: "TOOLS/Databricks/MS_Learn/21_Tables/checkpoint_v2"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/checkpoint-v2"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Checkpoint V2

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/features/checkpoint-v2)

<!-- explainer:start -->
> **From Microsoft Learn** - Checkpoint V2 supports more concurrent writers and reduces write conflicts on large or frequently updated Delta Lake tables on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/checkpoint-v2](https://learn.microsoft.com/en-us/azure/databricks/tables/features/checkpoint-v2); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Checkpoint V2 supports more concurrent writers and reduces write conflicts on large or frequently updated Delta Lake tables.

Delta Lake periodically writes checkpoints that record the state of the transaction log. Checkpoints speed up query planning by allowing Delta Lake to reconstruct table state without replaying the full transaction log.

You can read and write tables with checkpoint V2 in Databricks Runtime 13.3 LTS and above.

For the open-source protocol specification, see [checkpoint V2 in the Delta Lake protocol](https://github.com/delta-io/delta/blob/master/PROTOCOL.md#allowed-combinations-for-checkpoint-spec---checkpoint-file-naming).

## Enable checkpoint V2

Enable checkpoint V2 at the table level.

### Automatic enablement

Tables created with liquid clustering in Databricks Runtime 14.1 and above use checkpoint V2 by default. See [Compatibility for tables with liquid clustering](<clustering/_index.md>).

Automatic upgrades can automatically turn on checkpoint V2 for Unity Catalog managed tables. See [Automatic upgrades](<automatic_upgrades/_index.md>).

### Manual enablement

To enable checkpoint V2 on an existing Delta Lake table:

```sql
ALTER TABLE table_name SET TBLPROPERTIES ('delta.checkpointPolicy' = 'v2');
```

To enable checkpoint V2 on a new Delta Lake table:

```sql
CREATE TABLE table_name (...)
TBLPROPERTIES ('delta.checkpointPolicy' = 'v2');
```

Optionally, you can manually trigger a checkpoint. See [REORG TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-reorg-table).

## Downgrade to classic

To downgrade a table to classic checkpoints and fully remove checkpoint V2:

```sql
ALTER TABLE table_name DROP FEATURE v2Checkpoint;
```

See [Drop a Delta Lake table feature and downgrade table protocol](<drop_feature.md>).
