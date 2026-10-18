---
id: "TOOLS/SQL_Server/08_Operations/Resource_Governor/tempdb_space_resource_governance_walkthrough"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Resource_Governor"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance-walkthrough"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Examples to configure tempdb space resource governance

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance-walkthrough)

<!-- explainer:start -->
> **From Microsoft Learn** - Use examples to learn how to configure tempdb space resource governance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance-walkthrough](https://learn.microsoft.com/en-us/sql/relational-databases/resource-governor/tempdb-space-resource-governance-walkthrough); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2025 (17.x) and later versions

Examples in this article show you how to set limits on `tempdb` space consumption and view the consumption of `tempdb` space by each workload group. 

For an introduction to `tempdb` space resource governance, see [Tempdb space resource governance](<../tempdb_space_resource_governance/_index.md>).

These examples are intended to help you become familiar with `tempdb` space resource governance in a test, nonproduction environment.

Examples assume that resource governor isn't enabled initially and that its configuration isn't changed from the default. They also assume that any other workloads on your SQL Server instance aren't materially contributing to `tempdb` space consumption while you execute the scripts.

## Sections (read in order)

1. [Set a fixed limit for the `default` workload group](<01_Set_a_fixed_limit_for_the_default.md>)
2. [Set a percent limit for the `default` workload group](<02_Set_a_percent_limit_for_the_defaul.md>)
3. [Set a fixed limit for a user-defined workload group](<03_Set_a_fixed_limit_for_a_user_defin.md>)
4. [Related content](<04_Related_content.md>)
