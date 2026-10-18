---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/filters_and_masks/06_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row filters and column masks - Limitations

[← Data type mismatch behavior](<05_Data_type_mismatch_behavior.md>) · [overview ↑](<_index.md>) · section 6/6 of [Row filters and column masks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to govern your data at the row and column level using row filters and column masks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Databricks Runtime versions below 12.2 LTS do not support row filters or column masks. These runtimes fail securely, meaning that if you try to access tables from these runtimes, no data is returned.
- You cannot apply row-level security or column masks to a view.
- You cannot use Iceberg REST catalog or Unity REST APIs to access tables with row filters or column masks.
- Delta Lake APIs are not supported.
- OpenSharing providers cannot share tables with table-level row filters or column masks. Tables with ABAC-based row filters or column masks can be shared if the share owner is exempt from the policy. See [OpenSharing tables with ABAC policies or views that reference them](<../requirements_2c7fc2/_index.md>).
- OpenSharing recipients can apply row filters and column masks only to shared tables and foreign tables, not to streaming tables or materialized views.
- Path-based access to files in tables with policies is not supported.
- `MERGE` statements do not support tables with row filter or column-mask policies that contain nesting, aggregations, windows, limits, or non-deterministic functions.
- Databricks Runtime versions below 17.2 do not support `DELETE`, `UPDATE`, and `MERGE` on partitioned tables with row filter or column-mask policies defined on the partition column.
- Row-filter or column-mask policies with circular dependencies back to the original policies are not supported.
- Row filters and column masks cannot reference tables that also have active row filters or column masks. In ABAC configurations, you can work around this by excluding the policy function owner from the referenced table's policy.
- Time travel isn't supported with table-level row filters or column masks. Time travel with ABAC policies is supported in Beta for qualifying tables and compute. See [Time travel with ABAC policies](<../time_travel.md>).
- Deep and shallow clones are not supported on tables that have row-level security or column masks. In ABAC configurations, users who are explicitly excluded from a policy can still perform clone operations on the underlying data.
- You cannot create an AI Search index from a table that has row filters or column masks applied.
- Column masks cannot be applied to columns that are referenced by generated columns. See [Generated columns and column masks](<../../21_Tables/generated_columns/_index.md>).

### Dedicated access mode limitation

You cannot access a table with row filters or column masks from a dedicated access compute resource on Databricks Runtime 15.3 or below. You can use dedicated access mode on Databricks Runtime 15.4 LTS or above if your workspace is enabled for serverless compute. However, only read operations are supported on Databricks Runtime 15.4 through 16.2. Write operations (including `INSERT`, `UPDATE`, and `DELETE`) require Databricks Runtime 16.3 or above and must use supported patterns such as `MERGE INTO`.

When you query tables with row filters or column masks from dedicated access mode compute, Azure Databricks uses serverless compute to enforce fine-grained access controls (FGAC). As a result, all FGAC limitations and considerations apply. See [Fine-grained access control on dedicated compute](<../../18_Compute/single_user_fgac/_index.md>).
