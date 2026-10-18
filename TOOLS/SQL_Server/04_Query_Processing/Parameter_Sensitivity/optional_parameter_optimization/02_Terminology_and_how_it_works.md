---
id: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity/optional_parameter_optimization/02_Terminology_and_how_it_works"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/04_Query_Processing/Parameter_Sensitivity"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optional parameter plan optimization (OPPO) - Terminology and how it works

[← Overview](<01_Overview.md>) · [Use optional parameter plan optimization →](<03_Use_optional_parameter_plan_optimi.md>) · section 2/5 of [Optional parameter plan optimization (OPPO)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Optional parameter plan optimization improvement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization](https://learn.microsoft.com/en-us/sql/relational-databases/performance/optional-parameter-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

OPPO builds on the adaptive plan optimization (Multiplan) framework, which is also used by [Parameter Sensitive Plan optimization](<../parameter_sensitive_plan_optimization/_index.md>). By using Multiplan, the Database Engine can generate and cache multiple execution plans for a single query.

When the Database Engine detects an eligible optional parameter pattern, it creates:

- A dispatcher plan
- One or more query variants, each optimized for a specific parameter value state

At execution time:

- The Database Engine evaluates the parameter value.
- The Multiplan dispatcher selects the appropriate query variant.
- The selected query variant executes.

After the Database Engine selects a query variant, it simplifies predicates based on the actual parameter value. Consider the following expression:

```sql
@p1 IS NULL
```

In this example, the expression is simplified to a [constant result](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>) for the selected variant. This constant result folding allows the optimizer to generate execution plans that aren't valid in a single reusable plan.

By selecting plans in this way, OPPO enables efficient execution for different parameter states without requiring query rewrites or manual query hints.

OPPO and PSP optimization address different variations of parameter-related plan issues:

- PSP optimization selects plans based on estimated cardinality differences for equality or range predicates.

- OPPO selects plans based on whether a parameter value is `NULL`.

A single query might benefit from both or either feature depending on the predicates involved.

### Supported query patterns

Optional parameter plan optimization applies to queries where `NULL` checks on parameters affect execution plan validity. As an example, consider an application web form for a realty company that allows for optional filtering on the number of bedrooms for a particular listing. OPPO applies to disjunctive optional parameter predicates such as:

```sql
SELECT *
FROM Properties
WHERE bedrooms = @bedrooms
      OR @bedrooms IS NULL;
```

Even if [parameter markers](<../../Query_Optimizer/query_processing_architecture_guide/_index.md>) can sniff the `@bedrooms = 10` parameter, and you know that the cardinality for the number of bedrooms is likely to be very low, the optimizer doesn't produce a plan that seeks on an index that exists on the bedroom column, because that isn't a valid plan for the case where `@bedrooms` is `NULL`. The generated plan doesn't include a scan of the index.

Imagine if you could rewrite this query as two separate statements. Depending on the runtime value of the parameter, you could evaluate the following example:

```sql
IF @bedrooms IS NULL
    SELECT *
    FROM Properties;
ELSE
    SELECT *
    FROM Properties
    WHERE bedrooms = @bedrooms;
```

The feature can achieve this by using the Multiplan infrastructure, which allows a creation of a [dispatcher plan](<../parameter_sensitive_plan_optimization/01_Understand_parameterization_PSP_op.md#dispatcher-plan>) that dispatches a [query variant](<../parameter_sensitive_plan_optimization/01_Understand_parameterization_PSP_op.md#query-variant>).

OPPO embeds a system-generated `PLAN PER VALUE` query hint (`optional_predicate`) in the plan metadata to associate each query variant with its parameter state. This hint is system generated and embedded within the query text of the plan. This hint isn't valid for use by an application or to be applied manually.

Continuing with the previous example,

```sql
SELECT *
FROM Properties
WHERE bedrooms = @bedrooms
      OR @bedrooms IS NULL;
```

OPPO can generate two query variants that might have the following attributes added to them within the Showplan XML:

- `@bedrooms` is `NULL`. The query variant *folds* predicates based on the parameter value, allowing a scan-based plan to be generated.

  SELECT * FROM Properties PLAN PER VALUE(ObjectID = 1234, QueryVariantID = *1*, *optional_predicate*(@bedrooms is NULL))

- `@bedrooms IS NOT NULL`

  SELECT * FROM Properties WHERE bedrooms = @bedrooms PLAN PER VALUE(ObjectID = 1234, QueryVariantID = *2*, *optional_predicate*(@bedrooms is NULL))
