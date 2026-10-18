---
id: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity/optional_parameter_optimization/03_Use_optional_parameter_plan_optimi"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optional parameter plan optimization (OPPO) - Use optional parameter plan optimization

[← Terminology and how it works](<02_Terminology_and_how_it_works.md>) · [Remarks →](<04_Remarks.md>) · section 3/5 of [Optional parameter plan optimization (OPPO)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Optional parameter plan optimization improvement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To enable OPPO for a database, the following prerequisites are required:

- The database must use compatibility level 170.
- The `OPTIONAL_PARAMETER_OPTIMIZATION` database-scoped configuration must be enabled.

The `OPTIONAL_PARAMETER_OPTIMIZATION` database-scoped configuration is enabled by default, so a database using compatibility level 170 (the default in SQL Server 2025 (17.x)) uses OPPO by default.

You can ensure that a database uses OPPO in SQL Server 2025 (17.x) by executing the following statements:

```sql
ALTER DATABASE [<database-name-placeholder>]
SET COMPATIBILITY_LEVEL = 170;

ALTER DATABASE SCOPED CONFIGURATION
SET OPTIONAL_PARAMETER_OPTIMIZATION = ON;
```

To disable OPPO for a database, disable the `OPTIONAL_PARAMETER_OPTIMIZATION` database-scoped configuration:

```sql
ALTER DATABASE SCOPED CONFIGURATION
SET OPTIONAL_PARAMETER_OPTIMIZATION = OFF;
```

### Use optional parameter plan optimization via query hinting

Use the `DISABLE_OPTIONAL_PARAMETER_OPTIMIZATION` query hint to disable OPPO for a given query. Specify the hint via the `USE HINT` clause. For more information, see [Query hints](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query#use_hint).

This hint works under any compatibility level, and overrides the `OPTIONAL_PARAMETER_OPTIMIZATION` database-scoped configuration.

Specify the `DISABLE_OPTIONAL_PARAMETER_OPTIMIZATION` query hint directly in the query or via [Query Store hints](<../../Query_Store/query_store_hints/_index.md>).

### Extended Events

Use the following extended events for troubleshooting and diagnostics. These events are **not** required to use the feature.

- `optional_parameter_optimization_skipped_reason`: Occurs when OPPO decides that a query isn't eligible for optimization. This extended event follows the same pattern as the `parameter_sensitive_plan_optimization_skipped_reason` event that PSP optimization uses. Since a query can generate both PSP optimization and OPPO query variants, check both events to understand why one or neither feature engaged.

  The following query shows all of the possible reasons why PSP was skipped:

  ```sql
  SELECT map_value
  FROM sys.dm_xe_map_values
  WHERE [name] = 'opo_skipped_reason_enum'
  ORDER BY map_key;
  ```

- `query_with_optional_parameter_predicate`: This extended event follows the same pattern as the `query_with_parameter_sensitivity` event that PSP optimization uses. It includes the additional fields that are available in the improvements for PSP optimization.

  These fields display:

  - the number of predicates that the feature found interesting,
  - more details in JSON format regarding the interesting predicates, and
  - whether OPPO is supported for the predicate or predicates.
