---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policy_evaluation/01_Policy_evaluation_and_enforcement"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row filter and column mask policy evaluation and runtime behavior - Policy evaluation and enforcement

[← overview](<_index.md>) · [Fail-closed design →](<02_Fail_closed_design.md>) · section 1/5 of [Row filter and column mask policy evaluation and runtime behavior](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how ABAC policies are evaluated at query time, how multiple policy conflicts are handled, type casting, and fail-closed behavior in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a user queries a table, ABAC evaluation proceeds in two stages: policy evaluation in Unity Catalog and policy enforcement in the Databricks Runtime.

Different users may see different results from the same query because policy evaluation depends on the user's identity, group memberships, and the tags on the data they access. Changes to group membership or tag assignments dynamically alter the effective policies at query time.

### Policy evaluation (Unity Catalog)

For each table referenced in the query, Unity Catalog performs the following steps using that table's metadata (e.g., governed tag assignments), and the querying user's identity and group memberships:

1. Identifies all policies whose scope covers the queried table.
2. For each of these policies, checks whether the querying user is in the `TO` list and not in the `EXCEPT` list.
3. For each policy, evaluates whether the queried table matches the policy's conditions. Policy conditions can reference tags, including inherited tags, identity attributes, and context attributes. Column conditions must match at least one column.
4. If the policy applies, determines the effective row filter or column mask and sends it to the Databricks Runtime as part of the table metadata.

On a table, multiple policies can conflict (see [Conflicting filters and masks on a table](#multiple-filters)).

*When querying a table through a view*, two identities are involved. Access to the underlying tables is checked against the view owner's identity, while policies are evaluated against the querying user's identity, as outlined above. This lets users query a view without direct access to the underlying tables, while enforcing every policy applicable to the querier.

### Policy enforcement (Databricks Runtime)

The Databricks Runtime query planner translates the effective row filter or column mask into a secure view on top of the table scans that enforce filtering and masking during query execution. This is the same enforcement mechanism used for [table-level row filters and column masks](<../filters_and_masks/_index.md>).

## Time travel with ABAC policies

Time travel lets you query historical table data using a specific timestamp or version number. Time travel queries on qualifying tables enforce ABAC row filter and column mask policies. For more information, see [Time travel with ABAC policies](<../time_travel.md>).
