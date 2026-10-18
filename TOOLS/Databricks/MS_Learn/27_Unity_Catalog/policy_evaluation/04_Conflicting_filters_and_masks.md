---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policy_evaluation/04_Conflicting_filters_and_masks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row filter and column mask policy evaluation and runtime behavior - Conflicting filters and masks

[← Context attribute conditions](<03_Context_attribute_conditions.md>) · [Automatic type casting for column masks →](<05_Automatic_type_casting_for_column.md>) · section 4/5 of [Row filter and column mask policy evaluation and runtime behavior](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how ABAC policies are evaluated at query time, how multiple policy conflicts are handled, type casting, and fail-closed behavior in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Only one distinct row filter can be applied at query time for a given table and user. Similarly, only one distinct column mask per column can resolve at runtime for a given column and user. This prevents ambiguous results.

If multiple distinct filters or masks apply to the same user and table (or column), Azure Databricks blocks access and returns an error. For example:

- **A table-level filter or mask conflicts with an ABAC policy.** A table or column that already has a [manually applied row filter or column mask](<../manually_apply/_index.md>) conflicts with any ABAC-defined filter or mask on the same target.
- **A row filter's `USING COLUMNS` clause references a `MATCH COLUMNS` alias that matches multiple columns.** The `USING COLUMNS` clause passes column values to the UDF. If a `MATCH COLUMNS` alias in the `USING COLUMNS` clause matches more than one column, the engine cannot determine which column to pass to the UDF, and the query fails with an error.
- **A masked column is referenced in the `USING COLUMNS` clause of another policy.** If a column is masked by one policy, it cannot be used as an input argument in the `USING COLUMNS` clause of another policy.

Multiple ABAC policies can coexist for the same table or column if they result in the same effective filter or mask. For example, two policies that reference the same UDF with the same arguments resolve to the same filter or mask, and don't conflict.

### Troubleshooting policy conflicts

When Azure Databricks detects multiple distinct filters or masks during policy evaluation for a given user, it throws an [`INVALID_PARAMETER_VALUE.UC_ABAC_MULTIPLE_ROW_FILTERS`](https://docs.databricks.com/aws/en/error-messages/invalid-parameter-value-error-class) or [`COLUMN_MASKS_FEATURE_NOT_SUPPORTED.MULTIPLE_MASKS`](https://docs.databricks.com/aws/en/error-messages/error-classes) error and blocks access to the table until the conflict is resolved.

To diagnose and resolve:

1. Use [`SHOW EFFECTIVE POLICIES`](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-aux-show-policies) to see all policies that apply to the table.
2. Check [`INFORMATION_SCHEMA.ROW_FILTERS`](https://docs.databricks.com/aws/en/sql/language-manual/information-schema/row_filters) and [`INFORMATION_SCHEMA.COLUMN_MASKS`](https://docs.databricks.com/aws/en/sql/language-manual/information-schema/column_masks) to identify any table-level row filters or column masks that may conflict.
3. Check which policies overlap in their `TO`/`EXCEPT` principals and `WHEN`/`MATCH COLUMNS` conditions.
4. Resolve by:
   - **Refining policy conditions.** Update `WHEN` or `MATCH COLUMNS` clauses to be more specific so distinct policies target different tables or columns.
   - **Adjusting governed tags.** Review tag assignments on columns or tables that trigger unintended policy matches and remove or update them.
   - **Adjusting principals.** Update `TO`/`EXCEPT` clauses so each user is covered by at most one policy per table (for row filters) or per column (for column masks).
   - **Restructuring policies.** Consolidate overlapping policies into a single policy, or split broad policies into separate, explicitly targeted ones.
