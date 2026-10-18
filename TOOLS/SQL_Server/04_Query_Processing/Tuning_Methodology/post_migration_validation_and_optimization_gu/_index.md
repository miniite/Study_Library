---
id: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology/post_migration_validation_and_optimization_gu"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Tuning_Methodology"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Post-migration validation and optimization guide

**Learn page, split into 6 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the post-migration validation and optimization steps in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/post-migration-validation-and-optimization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The SQL Server post migration step is crucial for reconciling any data accuracy and completeness, and uncovering performance issues with the workload.

## Sections (read in order)

1. [Common performance scenarios + Query regressions due to change in cardinality estimator (CE) version](<01_Common_performance_scenarios_Query.md>)
2. [Sensitivity to parameter sniffing](<02_Sensitivity_to_parameter_sniffing.md>)
3. [Missing indexes](<03_Missing_indexes.md>)
4. [Inability to use predicates to filter data](<04_Inability_to_use_predicates_to_fil.md>)
5. [Use of table valued functions (multi-statement vs inline)](<05_Use_of_table_valued_functions_mult.md>)
6. [Related content](<06_Related_content.md>)
