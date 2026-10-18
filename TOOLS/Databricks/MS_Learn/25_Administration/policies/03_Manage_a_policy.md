---
id: "TOOLS/Databricks/MS_Learn/25_Administration/policies/03_Manage_a_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage compute policies - Manage a policy

[← Policy permissions](<02_Policy_permissions.md>) · [Enforce policy compliance →](<04_Enforce_policy_compliance.md>) · section 3/5 of [Create and manage compute policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to use policies that restrict cluster creation capabilities for users and user groups according to a predefined set of rules.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you create a policy, you can edit, clone, and delete it.

You can also monitor the policy's adoption by viewing the compute resources that use the policy. From the **Policies** page, click the policy you want to view. Then click the **Compute** or **Jobs** tabs to see a list of resources that use the policy.

### Edit a policy

You might want to edit a policy to update its permissions or its definitions. To edit a policy, select the policy from the Policies page then click **Edit**.

After you update a policy's definitions, the compute resources created using that policy aren't automatically updated with the new policy definitions. You can choose to update all or some of these compute resources using policy compliance enforcement. See [Enforce policy compliance](#compliance).

### Clone a policy

You can also use the cloning feature to create a new policy from an existing policy. Open the policy you want to clone then click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu and select **Clone** button. Then change any values of the fields that you want to modify and click **Create**.

### Delete a policy

Select the policy from the Policies page then click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu and select **Delete**. When asked if you're sure you want to delete the policy, click **Delete** again.

Any compute governed by a deleted policy can still run, but it cannot be edited unless the user has unrestricted cluster creation permissions.
