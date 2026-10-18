---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for ABAC policies

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/best-practices)

<!-- explainer:start -->
> **From Microsoft Learn** - Recommendations for designing and managing ABAC policies in Unity Catalog, including policy scope, tag taxonomy, principal targeting, and policy sprawl.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Consider the following best practices for ABAC policy design and tag governance.

## Standardize attributes and naming

Establish a consistent tagging taxonomy before creating policies. Agree on tag key names, allowed values, and naming conventions across teams. A small, well-defined set of tags is easier to manage than a proliferation of ad-hoc tags.

For example, use a single `sensitivity` tag with controlled values (`public`, `internal`, `confidential`, `restricted`) rather than multiple overlapping tags like `is_sensitive`, `data_class`, and `pii_level`.

## Control who can set tags

Tagging is a security boundary in ABAC. If a user can change tags on a data asset, they can change which policies apply to it. Wrong or missing tags can leave data unprotected or inaccessible because policies only apply when the right tags are in place.

- Restrict tag creation and modification to authorized data stewards or governance admins. See [Governed tags](<governed_tags/_index.md>) for how to configure tag permissions.
- Audit tag changes regularly using the [audit log system table](<../25_Administration/audit_logs.md>).

## Set fallback rules for unclassified data

Don't assume that all objects are correctly tagged. Use automation to enforce tagging standards and implement fallback mechanisms for unclassified data:

- Apply a default restrictive tag (like `classification : unverified`) to new objects until a data steward reviews them.
- Create a policy that restricts access to objects with the default tag.

For a detailed example, see [Prevent access until sensitive columns are tagged](<common_patterns/_index.md>).

## Define policies at the highest applicable scope

Attach policies at the catalog or schema level when possible. Table-level policies are rare and should be the exception.

Catalog-scoped policies evaluate against all tables in the catalog, and schema-scoped policies evaluate against all tables in the schema. When you add new tables, existing policies apply as long as their tags match the policy's conditions.

For an org-wide rule that must cover every catalog, including catalogs created later, attach the policy at the metastore level, the highest applicable scope. See [Metastore-level ABAC policies (Beta)](<metastore_policies/_index.md>).

## Avoid policy sprawl

ABAC is designed to reduce the number of access control rules, not increase them. If teams create too many tags and policies, the result is hard to manage and audit.

- Analyze your governance requirements before creating policies.
- Start with a small number of broad policies, such as PII masking across a catalog or regional row filtering.
- Avoid creating a separate policy for every edge case.
- Review policies periodically and consolidate overlapping ones.

Large numbers of policies and complex conditions can slow authorization checks. See [Performance considerations](<performance/_index.md>) for details.

## Audit direct grants and ABAC GRANT policies together

Tip

A user's effective privileges on a securable object are the union of both direct grants and ABAC GRANT policies. When reviewing access, check both direct grants and ABAC GRANT policies. Reviewing only one can give you an incomplete view of the user’s effective privileges. See [ABAC GRANT policies](<grant_policies/_index.md>).

## Prefer TO/EXCEPT for principal targeting

For row filter and column mask policies, use the policy's `TO` and `EXCEPT` clauses to define which users and groups the policy applies to. This keeps UDF logic simple. The `EXCEPT` clause excludes specific users from the policy entirely so they are not subject to any filtering or masking. When complex conditional logic is required, identity functions like `is_account_group_member()` inside UDFs remain a valid option.

For GRANT policies, `TO` and `EXCEPT` are the only mechanisms for targeting principals because GRANT policies do not use UDFs.

You can also target users by an identity attribute such as `department`. When the attribute already exists in your identity provider, one column mask policy covers every value of the attribute, so you avoid creating a separate group and policy for each one. Make sure users without a value for the attribute do not get access by default. See [Mask a column based on attributes of the querying user](<common_patterns/_index.md>).

For details, see [Approach for targeting principals](<performance/_index.md>).

## Plan for dynamic policy evaluation

ABAC policies are dynamic. Unlike table-level row filters and column masks, which are directly visible on the table definition, ABAC policies evaluate at query time based on the user's identity and group memberships, and the tags on the data object in the policy scope. This can make it harder for data consumers and table owners to understand which access rules apply to a given table.

- Use [`SHOW EFFECTIVE POLICIES`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-policies) to determine what applies to a specific table.
- Document your tagging taxonomy, policies, and group management approach so that teams can understand the governance model without inspecting each policy individually.
- If transparency is critical for a specific table, consider using [table-level row filters and column masks](<abac_vs_rls_cm.md>) for that isolated case instead. Make sure to address possible conflicts first.

## Learn more

| Topic | Description |
| --- | --- |
| [ABAC DENY policies (Beta)](<deny_policies/_index.md>) | How to deny the `MANAGE ACCESS CONTROL` privilege with DENY policies (Beta), including behavior, best practices, and limitations. |
| [Performance considerations](<performance/_index.md>) | How ABAC policy design affects query performance, and how to optimize and test your policies. |
| [When to use ABAC vs table-level row filters and column masks](<abac_vs_rls_cm.md>) | Differences in scope, ownership, and how to choose between the two approaches. |
| [OpenSharing and ABAC](<opensharing.md>) | How to share ABAC-protected tables through OpenSharing, handle recipient-side policies, and set up recipient-local views. |
| [Time travel with ABAC policies](<time_travel.md>) | Requirements, policy behavior, and limitations for querying historical versions of tables protected by ABAC policies. |
| [Use RBAC with ABAC](<../26_Security_compliance/abac_interaction/_index.md>) | How ABAC policies behave when users assume a role under RBAC, including identity-function behavior (`current_user()`, `is_member`, `is_account_group_member`) and combined-use patterns. |
