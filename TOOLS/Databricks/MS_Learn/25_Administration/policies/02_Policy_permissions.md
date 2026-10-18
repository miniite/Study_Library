---
id: "TOOLS/Databricks/MS_Learn/25_Administration/policies/02_Policy_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage compute policies - Policy permissions

[← What are compute policies? + Create a policy](<01_What_are_compute_policies_Create_a.md>) · [Manage a policy →](<03_Manage_a_policy.md>) · section 2/5 of [Create and manage compute policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to use policies that restrict cluster creation capabilities for users and user groups according to a predefined set of rules.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, workspace admins have permissions on all policies. Non-admin users must be granted permissions on a policy to access it.

If a user has unrestricted cluster creation permissions, then they will also have access to the **Unrestricted** policy. This allows them to create fully configurable compute resources.

If a user doesn't have access to any policies, the policy dropdown does not display in their UI.

### Restrict the number of compute resources per users

Policy permissions allow you to set a max number of compute resources per user. This determines how many resources a user can create using that policy. If the user exceeds the limit, the operation fails.

To restrict the number of resources a user can create using a policy, enter a value into the **Max compute resources per user** setting under **Advanced options**.

Note

Azure Databricks doesn't proactively terminate resources to maintain the limit. If a user has three compute resources running with the policy and the workspace admin reduces the limit to one, the three resources will continue to run. Extra resources must be manually terminated to comply with the limit.
