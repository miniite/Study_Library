---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/abac_interaction/01_How_identity_functions_behave_when"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/abac-interaction"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use RBAC with ABAC - How identity functions behave when assuming a role

[← overview](<_index.md>) · [Common pitfall: row-level security views built on `current_user()` →](<02_Common_pitfall_row_level_security.md>) · section 1/3 of [Use RBAC with ABAC](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how Databricks RBAC interacts with attribute-based access control (ABAC) in Unity Catalog, including identity-function behavior and combined-use patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/abac-interaction](https://learn.microsoft.com/en-us/azure/databricks/security/auth/rbac/abac-interaction); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Unity Catalog identity-related SQL functions resolve against the session's active identity, not the underlying authenticating user. When a user assumes a role, the active session identity becomes the role:

| Function | When user acts as their user identity | When user assumes a role |
| --- | --- | --- |
| [`current_user()`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/current_user) | Returns the user's username | Returns the assumed role's name |
| [`is_member(group)`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/is_member) | Returns `true` if the user is a member of the group (a workspace-local group, or an account group assigned to the workspace) | Returns `true` only if the assumed role is itself a member of `group`. Returns `false` for groups the underlying user is a member of but the assumed role is not. |
| [`is_account_group_member(group)`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/is_account_group_member) | Returns `true` if the user is a member of the account-level group | Same as `is_member`: returns `true` only based on the assumed role's group memberships, not the underlying user's. |

ABAC policies that reference these functions evaluate against the **assumed role**, not the user. The assumed role is the active identity for ABAC policy evaluation, Unity Catalog grant resolution, and audit attribution. As a result, assuming a role changes the behavior of existing policies and views that were built around per-user identity.

Note

A role is not automatically a member of itself. When a user assumes role `G`, `current_user()` returns `G`, but `is_member('G')` and `is_account_group_member('G')` return `false` unless `G` was explicitly added as a member of itself. To match on the assumed role in a policy, compare against `current_user()` rather than testing membership with `is_member` or `is_account_group_member`.
