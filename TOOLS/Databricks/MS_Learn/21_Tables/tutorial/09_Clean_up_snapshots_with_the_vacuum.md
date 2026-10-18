---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tutorial/09_Clean_up_snapshots_with_the_vacuum"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create and manage Delta Lake tables - Clean up snapshots with the vacuum operation

[← Optimize a table](<08_Optimize_a_table.md>) · [overview ↑](<_index.md>) · section 9/9 of [Tutorial: Create and manage Delta Lake tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Create, upsert, read, write, update, delete, display history, query using time travel, optimize, liquid clustering, and clean up operations for Delta Lake tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial](https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Delta Lake has snapshot isolation for reads, which means that it is safe to run an optimize operation while other users or jobs are querying the table. However, you should eventually clean up old snapshots because doing so reduces storage costs, improves query performance, and ensures data compliance. Run the `VACUUM` operation to clean up old snapshots. See [VACUUM](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-vacuum).

### Python

```python
from delta.tables import *

deltaTable = DeltaTable.forName(spark, "workspace.default.people_10k")
deltaTable.vacuum()
```

### Scala

```scala
import io.delta.tables._

val deltaTable = DeltaTable.forName(spark, "workspace.default.people_10k")
deltaTable.vacuum()
```

### SQL

```sql
VACUUM workspace.default.people_10k
```

For more information on using the vacuum operation effectively, see [Remove unused data files with vacuum](<../vacuum/_index.md>).

## Additional resources

- [Use liquid clustering for tables](<../clustering/_index.md>)
- [Best practices: Delta Lake](<../best_practices.md>)
- [What is Delta Lake in Azure Databricks?](<../delta/_index.md>)
