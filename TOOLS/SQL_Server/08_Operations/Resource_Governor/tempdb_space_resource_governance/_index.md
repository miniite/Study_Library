---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/tempdb_space_resource_governance"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tempdb space resource governance

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Resource Governor to prevent runaway workloads from consuming a large amount of space in tempdb.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2025 (17.x) and later versions

When you enable `tempdb` space resource governance, you improve reliability and avoid outages by preventing runaway queries or workloads from consuming a large amount of space in `tempdb`.

Starting with SQL Server 2025 (17.x), you can use the [resource governor](<../resource_governor/_index.md>) to enforce a limit on the total amount of `tempdb` space consumed by a workload group. When a request (a query) attempts to exceed the limit, resource governor aborts it with a distinct error indicating that the workload group limit is enforced.

In effect, you can partition the shared `tempdb` space among different workloads. For example, you can set a higher limit for a workload group used by a mission-critical application, and set a lower limit for the `default` workload group used by all other workloads.

For step-by-step configuration examples, see [Tutorial: Examples to configure tempdb space resource governance](<../tempdb_space_resource_governance_walkthrough/_index.md>).

## Sections (read in order)

1. [Get started with resource governor + Set limits on tempdb space consumption](<01_Get_started_with_resource_governor.md>)
2. [How it works](<02_How_it_works.md>)
3. [Best practices for tempdb space resource governance](<03_Best_practices_for_tempdb_space_re.md>)
4. [Examples](<04_Examples.md>)
5. [Related content](<05_Related_content.md>)
