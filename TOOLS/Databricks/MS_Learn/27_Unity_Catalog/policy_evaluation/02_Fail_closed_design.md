---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/policy_evaluation/02_Fail_closed_design"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Row filter and column mask policy evaluation and runtime behavior - Fail-closed design

[← Policy evaluation and enforcement](<01_Policy_evaluation_and_enforcement.md>) · [Context attribute conditions →](<03_Context_attribute_conditions.md>) · section 2/5 of [Row filter and column mask policy evaluation and runtime behavior](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how ABAC policies are evaluated at query time, how multiple policy conflicts are handled, type casting, and fail-closed behavior in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/policy-evaluation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

ABAC follows a fail-closed model, where Azure Databricks defaults to denying access if it cannot verify security. Azure Databricks only allows access to ABAC-secured tables when it can safely enforce all applicable policies. This applies to unsupported compute versions, specific operations on the underlying table data, and situations where a policy's dependencies (tags or functions) have been removed.

### Unsupported compute versions

ABAC policies require Databricks Runtime 16.4 or above, or serverless compute. If a user attempts to access an ABAC-secured table from an unsupported version, the query fails closed (access is denied) to prevent unprotected data exposure.

On [dedicated access mode](<../../18_Compute/dedicated_overview.md>), Azure Databricks delegates enforcement to serverless compute to guarantee that fine-grained access controls are applied. To allow users on older runtimes to access these tables, you must explicitly exempt them from the policies.

### Unsupported operations on protected data

Certain operations are incompatible with row filters or column masks. These operations fail rather than bypass enforcement. To run them, the principal must be listed in the `EXCEPT` clause of every ABAC policy that applies to the table. Exempt principals are not subject to the policy, so Azure Databricks does not need to enforce it and can safely allow the operation.

Operations that require the executing principal to be exempt include pipeline refreshes, backup processes, and administrative workflows such as the following:

- Accessing ABAC-secured tables from compute running Databricks Runtime versions below 16.4
- Deep and shallow cloning
- OpenSharing, where the share owner must be exempt from the policy and have the required [OpenSharing permissions](<../../10_Data_sharing/opensharing/_index.md>). Note that the policy does not govern the recipient's access.
- AI Search index creation and syncing

For more details on these and other limitations, see [Requirements, quotas, and limitations for row filter and column mask policies](<../requirements_2c7fc2/_index.md>).

### Removed policy dependencies

ABAC policies depend on governed tags and UDFs. If any of these dependencies are removed while a policy still references them, queries against tables in the policy's scope fail.

#### Governed tag deletion

If you delete a governed tag that an ABAC policy references, all queries against the object where the policy is attached and its child objects fail with an [`INVALID_PARAMETER_VALUE.UC_ABAC_UNKNOWN_TAG_POLICY`](https://docs.databricks.com/aws/en/error-messages/invalid-parameter-value-error-class) error. This occurs even if the tag was not applied to the queried tables.

When a governed tag is deleted, it becomes an ungoverned tag. The allowed value restrictions are removed, and anyone with `APPLY TAG` can modify values without the `ASSIGN` privilege.

Warning

The UI and API do not prevent deleting a governed tag that is referenced in an ABAC policy. Before deleting a governed tag, ensure that no ABAC policy references it.

To resolve the error, either restore the deleted tag, or update or delete the policy that references it. See [Create and manage governed tags](<../manage_governed_tags.md>).

#### Deleting a column that is tagged

Azure Databricks prevents deleting a column that has a governed tag applied. To drop the column, a user with `ASSIGN` on the tag and `APPLY TAG` on the object must first remove the tag, then the column can be deleted.

This is relevant for declarative pipelines and other automated workflows that modify table schemas. If a pipeline attempts to drop a tagged column, the operation fails. To unblock the pipeline, a user with the required tag permissions must remove the tag, run the pipeline so the schema change succeeds, and then reapply the tag to the relevant columns. If the tag is not reapplied, queries against the data will fail because the policy is still in scope but the expected tag is no longer on the object.

#### Policy-referenced function deletion

If a UDF referenced by a policy is deleted while the policy is still in scope, queries against tables in that scope fail with [`UC_DEPENDENCY_DOES_NOT_EXIST`](https://kb.databricks.com/delta/query-failing-with-uc_dependency_does_not_exist-in-unity-catalog). To resolve, either restore the function or update the policy to reference a different UDF.

## Identity attribute conditions

Identity attribute functions (`has_identity_attribute_value` and `has_identity_attribute_tag_match`) resolve as follows:

- If the user has no value for the attribute, has no attributes at all, or the policy names an attribute that does not exist, the function returns `false`. It does not raise an error. Because a missing value returns `false`, phrase conditions so that a missing value restricts access rather than grants it.
- If a policy passes `has_identity_attribute_tag_match` a governed tag key that does not exist, policy creation fails.
