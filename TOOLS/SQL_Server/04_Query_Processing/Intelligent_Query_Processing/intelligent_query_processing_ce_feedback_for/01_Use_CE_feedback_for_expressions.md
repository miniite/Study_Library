---
id: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/intelligent_query_processing_ce_feedback_for/01_Use_CE_feedback_for_expressions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-ce-feedback-for-expressions"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Cardinality estimation (CE) feedback for expressions - Use CE feedback for expressions

[← overview](<_index.md>) · [How it works →](<02_How_it_works.md>) · section 1/3 of [Cardinality estimation (CE) feedback for expressions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Describes the CE feedback for expressions feature in SQL Server 2025.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-ce-feedback-for-expressions](https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-ce-feedback-for-expressions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

CE Feedback for Expressions monitors query executions and identifies subexpressions that consistently result in cardinality misestimation. Feedback is generated based on observed patterns and applied during query compilation to improve estimation accuracy.

### Prerequisites and configuration

To use CE Feedback for Expressions, the following prerequisites must be met:

- The database must use **compatibility level 160 or later**.
- The `CE_FEEDBACK_FOR_EXPRESSIONS` database-scoped configuration must be enabled (enabled by default).
- To check the current status of the database scoped configuration:

```sql
SELECT name,
       value,
       value_for_secondary
FROM sys.database_scoped_configurations
WHERE name = 'CE_FEEDBACK_FOR_EXPRESSIONS';
```

The feature can be enabled on a database with the following database scoped configuration command:

```sql
ALTER DATABASE SCOPED CONFIGURATION SET CE_FEEDBACK_FOR_EXPRESSIONS = ON;
```

To disable the feedback for expressions feature for a database, disable the `CE_FEEDBACK_FOR_EXPRESSIONS` database-scoped configuration:

```sql
ALTER DATABASE SCOPED CONFIGURATION SET CE_FEEDBACK_FOR_EXPRESSIONS = OFF;
```
