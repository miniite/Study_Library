---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/reorganize_and_rebuild_indexes/09_What_to_consider_before_performing"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize index maintenance to improve query performance and reduce resource consumption - What to consider before performing index maintenance

[← Index maintenance methods: reorganize and rebuild - Considerations specific to reorganizing a columnstore index](<08_Index_maintenance_methods_reorgani.md>) · [Index maintenance strategy →](<10_Index_maintenance_strategy.md>) · section 9/13 of [Optimize index maintenance to improve query performance and reduce resource consumption](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/13)** - This article describes index maintenance concepts, and a recommended strategy to maintain indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Index maintenance, performed by either reorganizing or rebuilding an index, is resource-intensive. It causes a significant increase in CPU utilization, memory used, and storage I/O. However, depending on the database workload and other factors, the benefits it provides range from vitally important to minuscule.

To avoid unnecessary resource utilization that, avoid performing index maintenance indiscriminately. Instead, performance benefits from index maintenance should be determined empirically for each workload using the recommended [strategy](#index-maintenance-strategy), and weighed against resource costs and workload impact needed to achieve these benefits.

The likelihood of seeing performance benefits from reorganizing or rebuilding an index is higher when the index is heavily fragmented, or when its page density is low. However, these aren't the only things to consider. Factors such as query patterns (transaction processing vs. analytics and reporting), storage subsystem behavior, available memory, and database engine improvements over time all play a role.

> **Important**
> Index maintenance decisions should be made after considering multiple factors in the specific context of each workload, including the resource cost of maintenance. They shouldn't be based on fixed fragmentation or page density thresholds alone.

### A positive side effect of index rebuild

Customers often observe performance improvements after rebuilding indexes. However, in many cases these improvements are unrelated to reducing fragmentation or increasing page density.

An index rebuild has an important benefit: it updates [statistics](<../../../03_Statistics_and_Cardinality/Statistics_Objects/statistics/_index.md>) on key columns of the index by scanning all rows in the index. This is the equivalent of executing `UPDATE STATISTICS ... WITH FULLSCAN`, which makes statistics current and sometimes improves their quality compared to the default sampled statistics update. When statistics are updated, query plans that reference them are recompiled. If the previous plan for a query wasn't optimal because of stale statistics, insufficient statistics sampling ratio, or for other reasons, the recompiled plan often performs better.

Customers often incorrectly attribute this improvement to the index rebuild itself, taking it to be result of reduced fragmentation and increased page density. In reality, the same benefit can often be achieved at a much lower resource cost by [updating statistics](<../../../03_Statistics_and_Cardinality/Statistics_Maintenance/update_statistics.md>) instead of rebuilding indexes.

For more information, see [Statistics update during index build](#statistics-update-during-index-build).

> **Tip**
> Resource cost of updating statistics is minor compared to index rebuild, and the operation often completes in minutes. Index rebuilds can take hours.
