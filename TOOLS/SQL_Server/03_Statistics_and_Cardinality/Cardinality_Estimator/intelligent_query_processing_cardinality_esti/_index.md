---
id: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator/intelligent_query_processing_cardinality_esti"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/03_Statistics_and_Cardinality/Cardinality_Estimator"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-cardinality-estimation-feedback"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cardinality estimation (CE) feedback

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-cardinality-estimation-feedback)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about query processing feedback features, part of the Intelligent Query Processing (IQP) feature set.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-cardinality-estimation-feedback](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-cardinality-estimation-feedback); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2022 (16.x) and later versions ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Starting with SQL Server 2022 (16.x), the Cardinality Estimation (CE) feedback is part of the [intelligent query processing family of features](<../../../04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing/_index.md>) and addresses suboptimal query execution plans for repeating queries when these issues result from incorrect CE model assumptions. This scenario helps with reducing regression risks related to the default CE when upgrading from older versions of the Database Engine.

Because no single set of CE models and assumptions can accommodate the vast array of customer workloads and data distributions, CE feedback provides an adaptable solution based on query runtime characteristics. CE feedback identifies and uses a model assumption that better fits a given query and data distribution to improve query execution plan quality. Currently, CE feedback can identify plan operators where the estimated number of rows and the actual number of rows are very different. Feedback is applied when significant model estimation errors occur, and there's a viable alternate model to try.

For other query feedback features, see [Memory grant feedback](<../../../04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_memory_grant_fee/_index.md>) and [Degree of parallelism (DOP) feedback](<../../../04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_degree_paralleli.md>).

## Sections (read in order)

1. [Understand cardinality estimation (CE) feedback + Cardinality estimation (CE) feedback implementation](<01_Understand_cardinality_estimation.md>)
2. [Considerations for cardinality estimation (CE) feedback](<02_Considerations_for_cardinality_est.md>)
3. [Persistence for cardinality estimation (CE) feedback](<03_Persistence_for_cardinality_estima.md>)
4. [Known issues with cardinality estimation (CE) feedback](<04_Known_issues_with_cardinality_esti.md>)
5. [Related content](<05_Related_content.md>)
