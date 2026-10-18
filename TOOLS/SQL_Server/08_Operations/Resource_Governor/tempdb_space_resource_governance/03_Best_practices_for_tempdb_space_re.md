---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/tempdb_space_resource_governance/03_Best_practices_for_tempdb_space_re"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tempdb space resource governance - Best practices for tempdb space resource governance

[← How it works](<02_How_it_works.md>) · [Examples →](<04_Examples.md>) · section 3/5 of [Tempdb space resource governance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Use Resource Governor to prevent runaway workloads from consuming a large amount of space in tempdb.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before configuring `tempdb` space resource governance, consider the following best practices:

- Review the general [best practices](<../resource_governor_walkthrough/05_Resource_governor_best_practices.md#resource-governor-best-practices>) for resource governor.
- For most scenarios, avoid setting the `tempdb` space consumption limit to a small value or zero, particularly for the `default` workload group. If you set this limit to a small value or zero, many common tasks might start failing if they need to allocate space in `tempdb`. For example, if you set either the fixed or the percent limit to 0 for the `default` workload group, you might not be able to open Object Explorer in SQL Server Management Studio (SSMS).
- Unless you create custom workload groups and a classifier function that places workloads in their dedicated groups, avoid limiting `tempdb` usage of the `default` workload group. If you limit `tempdb` space consumption by the `default` workload group, queries might return error 1138. This error occurs when `tempdb` still has unused space that can't be consumed by any user workload.
- The sum of `GROUP_MAX_TEMPDB_DATA_MB` values for all workload groups can exceed the maximum `tempdb` size. For example, if the maximum `tempdb` size is 100 GB, the `GROUP_MAX_TEMPDB_DATA_MB` limits for workload group *A* and workload group *B* can be 80 GB each.

    This approach still prevents each workload group from consuming all space in `tempdb` by leaving 20 GB for other workload groups. At the same time, you avoid unnecessary query aborts when free `tempdb` space is still available because workload groups *A* and *B* aren't likely to consume a large amount of `tempdb` space at the same time.

    Similarly, the sum of `GROUP_MAX_TEMPDB_DATA_PERCENT` values for all workload groups can exceed 100 percent. You can allocate more `tempdb` space to each group if you know that multiple groups are unlikely to cause high `tempdb` usage at the same time.
