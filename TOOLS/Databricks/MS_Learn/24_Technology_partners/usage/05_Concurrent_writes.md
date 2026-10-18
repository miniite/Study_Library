---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/usage/05_Concurrent_writes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure Databricks data on Microsoft Power Platform - Concurrent writes

[← Conduct batch updates](<04_Conduct_batch_updates.md>) · [overview ↑](<_index.md>) · section 5/5 of [Use Azure Databricks data on Microsoft Power Platform](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to build apps in Power Apps and flows in Power Automate using Databricks data on Microsoft Power Platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage](https://learn.microsoft.com/en-us/azure/databricks/integrations/msft-power-platform/usage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Row-level concurrency reduces conflicts between concurrent write operations by detecting changes at the row-level and automatically resolving conflicts that occur when concurrent writes update or delete different rows in the same data file.

Row-level concurrency is included in Databricks Runtime 14.2 or above. Row-level concurrency is supported by default for the following types of tables:

- Tables with deletion vectors enabled and without partitioning
- Tables with liquid clustering, unless deletion vectors are disabled

To enable deletion vectors, run the following SQL command.

```sql
ALTER TABLE table_name SET TBLPROPERTIES ('delta.enableDeletionVectors' = true);
```

For more information about concurrent write conflicts in Azure Databricks, see [Isolation levels and write conflicts](<../../21_Tables/isolation.md>).

## Limitations

### Power Apps limitations

The following PowerFx formulas calculate values using only the data retrieved locally:

| Category | Formula |
| --- | --- |
| Table function | - GroupBy - Distinct |
| Aggregation | - CountRows - StdevP - StdevS |
