---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/requirements_2c7fc2/02_ABAC_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/requirements"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Requirements, quotas, and limitations for row filter and column mask policies - ABAC limitations

[← Compute requirements](<01_Compute_requirements.md>) · [overview ↑](<_index.md>) · section 2/2 of [Requirements, quotas, and limitations for row filter and column mask policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - ABAC compute requirements, policy quotas, and limitations including views, materialized views, OpenSharing, and AI Search in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/requirements](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/requirements); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Identity attributes in policy conditions

The `has_identity_attribute_value` and `has_identity_attribute_tag_match` functions evaluate the identity attributes of the user running the query. They are supported in the `WHEN` clause of column mask policies. The following limitations apply:

- They are not supported in the `MATCH COLUMNS` clause of column mask policies.
- They are not supported in `GRANT` or `DENY` policies.
- The policy creation interface in Catalog Explorer does not support attribute functions. Use SQL to create these policies.

For usage patterns, see [Mask a column based on attributes of the querying user](<../common_patterns/_index.md>).

### Access from older runtimes

Standard and dedicated compute on Databricks Runtime versions earlier than 16.4 can't access ABAC-secured tables. If you need certain workloads to continue running on an older runtime, scope the ABAC policy to a specific group instead of applying it broadly. Add only the users or principals you want the policy to apply to that group, and exclude the principal that runs the older-runtime workload using the `EXCEPT` clause. Users outside the group retain full access to the underlying tables. This allows that workload to continue accessing the tables while you transition to a supported runtime.

### ABAC policies on views

Important

Applying ABAC policies to views is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must enable the **ABAC on Views** preview from the workspace settings **Previews** page, and you must use Databricks Runtime 19 or above. See  [Manage workspace-level previews](<../../25_Administration/manage_previews.md#workspace>).

The following requirements and limitations apply to policies on views:

- **Metric views are not supported**: You can't apply ABAC policies to metric views.
- **A single query can layer at most 20 policies**: A base table can have a policy, and each view built on top of it can have its own policy. When a query reads through a view, all applicable policies apply, at each level of the hierarchy. If more than 20 policies would apply, the query fails.
- **`CREATE OR REPLACE VIEW` drops governed tags and directly attached policies**: Replacing a view with a `CREATE OR REPLACE` statement clears the view's metadata, along with its governed tags and any directly attached policies. To preserve metadata, use `ALTER VIEW` instead. If you do use `CREATE OR REPLACE`, reapply the governed tags and policies afterward.
- **Columns with governed tags cannot be dropped until the tags are removed**: As with [base tables](<../policy_evaluation/_index.md>), governed tags must be removed from a view's column before dropping it. Otherwise, policies that depend on the tag could drop inadvertently.
- **ABAC policies can't be applied to a shared view on the recipient side**: When you share a view through OpenSharing, the recipient can't apply ABAC policies to that shared view. To enforce policies on the recipient side, share the base tables instead and have the recipient create recipient-local views over them, with ABAC policies on the shared tables. See [Recipient-local views over shared tables](<../opensharing.md#recipient-views>).

### ABAC policies on materialized views and streaming tables

When a pipeline refreshes a materialized view or streaming table, it evaluates policies using the pipeline owner's or run-as identity. If that identity is subject to an ABAC policy, the materialized view or streaming table permanently contains masked or filtered data. To avoid this, add the pipeline owner or run-as identity to the `EXCEPT` clause of ABAC policies associated with all the tables being read during the pipeline refresh. Use the `TO` clause to specify which users and groups receive masked or filtered data.

### OpenSharing tables with ABAC policies or views that reference them

Tables with ABAC policies or views that reference tables with ABAC policies can only be shared through OpenSharing if the share owner is exempt from the policy (listed in the `EXCEPT` clause). The policy doesn't govern the recipient's access. Recipients can apply their own ABAC policies to shared tables to enforce access control on their side.

- For share providers, see [Add tables and schemas secured by ABAC policies to a share](<../../10_Data_sharing/create_share/_index.md>).
- For share recipients, see [Read ABAC-secured data and apply ABAC policies](<../../10_Data_sharing/read_data_databricks/_index.md>).

For details on how to use OpenSharing with ABAC, see [OpenSharing and ABAC](<../opensharing.md>).

### Cloning tables with ABAC policies

Deep and shallow clones aren't supported on tables with ABAC policies. To clone a table, use a service principal or group that is listed in the `EXCEPT` clause of every policy that applies to the table.

Important

Exempted principals see unfiltered, unmasked data. Only exempt trusted identities such as service principals used for ETL or pipeline workloads.

For example, the following policy masks PII columns for all users except the `etl_service_principal`, which can clone the table:

```sql
CREATE POLICY mask_pii
ON CATALOG prod
COLUMN MASK prod.governance.mask_value
TO `account users`
EXCEPT `etl_service_principal`
FOR TABLES
MATCH COLUMNS
  has_tag_value('pii', 'ssn') AS ssn
ON COLUMN ssn;
```

### AI Search indexes and ABAC policies

ABAC policies on a source table don't apply to AI Search indexes created from that table. The index syncs all rows from the source table and doesn't enforce row filter or column mask policies when serving queries.

For tables with column masks, you can exclude masked columns from the index using the [columns to sync](<../../13_Develop_agents/create_ai_search/_index.md>) setting.

### Multiple policies on the same table or column for the same user

Only one distinct row filter can resolve at runtime for a given table and a given user, and only one distinct column mask can resolve for a given column and a given user. You can define multiple policies, but when a user queries the table, only one policy's conditions must match. If multiple distinct row filters or column masks apply to the same user and table or column, Azure Databricks blocks access and returns an error. Multiple policies are allowed if they resolve to the same row filter or column mask UDF with the same arguments.

For details, see [Conflicting filters and masks](<../policy_evaluation/_index.md>).

### ABAC on dedicated compute

For limitations of ABAC on dedicated compute, see [Limitations](<../../18_Compute/single_user_fgac/03_Limitations.md#limitations>).

### Limitations common to ABAC and table-level row filters and column masks

For general limitations of row filters and column masks that apply to both ABAC and [table-level row filters and column masks](<../filters_and_masks/_index.md>), see [Limitations](<../filters_and_masks/_index.md>).
