---
id: "TOOLS/Databricks/MS_Learn/25_Administration/policies/04_Enforce_policy_compliance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage compute policies - Enforce policy compliance

[← Manage a policy](<03_Manage_a_policy.md>) · [Add compute to a policy →](<05_Add_compute_to_a_policy.md>) · section 4/5 of [Create and manage compute policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to use policies that restrict cluster creation capabilities for users and user groups according to a predefined set of rules.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you edit a policy, the compute resources created using that policy do not automatically update to adhere to the new policy rules. To view a list of compute resources governed by the policy, click the policy in the UI to view the all-purpose compute and jobs that use the policy.

These lists will also tell you if any compute resources are out of compliance with the current policy definitions.

![Policy compliance shared compute UI](<../../_media/policy_compliance_7170cc_679736.png>)

To update compute resources to comply with a policy:

1. From the **Policies** page, click the policy you have updated.
2. View the **All-purpose** or **Jobs** sections to see a list of resources or jobs that use the policy. The **Compliance** column tells you which resources are in compliance with the current policy definitions.
3. Click **Enforce all** to update all compute resources in the list that are out of compliance. You can also individually update compute resources by clicking the **Enforce** button in the resource's row.
4. For all-purpose compute, choose how to apply the updates:

   - **Enforce on next restart** (default): Schedules the configuration update to apply the next time the compute terminates or restarts. Running workloads aren't interrupted. Only workspace admins can schedule or cancel deferred enforcement.
   - **Restart and enforce**: Immediately restarts the compute and applies the updated configuration.

   Jobs compute is always enforced immediately, because enforcement doesn't require running job runs to terminate.
5. Click **Enforce** to make the updates. After the enforcement operation is completed you are given a summary of the changes made.
6. Click **Done**.

Note

When you enforce policy compliance, array-type attributes such as init scripts are matched by index position. If a policy defines a value at a given position, the existing value at that position is replaced. The replaced value is not moved to another position in the array. To preview the changes before enforcing, click **Enforce** next to an individual resource to see how its attributes will be updated.

### Scan resources for compliance

Note

The compliance scan is rolling out gradually and might not appear in every workspace.

A compliance scan checks every classic all-purpose and jobs compute resources under a policy and reports which resources are out of compliance. For each resource, the compliance scan shows the policy rules the resource violates, the resource owner, and whether enforcement can bring it into compliance or the owner must edit it manually. Use a scan to review an entire policy at once, rather than checking the **Compliance** column for each resource.

To scan the resources under a policy:

1. From the **Policies** page, click the policy you want to check.
2. On the **Overview** tab, in the **Enforcement** section, click **Scan all resources for compliance**.
3. In the **Compliance scan results** dialog, wait for the scan to finish. To stop a running scan, click **Cancel**.

The dialog lists only out-of-compliance resources. Each row shows the resource **Type**, **Owner**, the **Out-of-compliance rules** the resource violates, and a **Status**. To see a rule's current value and the value that enforcement applies, hover over the rule.

A resource has one of the following statuses:

- **Auto-fixable**: Enforcement can bring the resource into compliance without a manual edit. If enforcement doesn't fix it, edit the resource manually.
- **Manual edit required**: Enforcement can't bring the resource into compliance. The owner must edit it manually.
- **Enforce scheduled**: A deferred enforcement is scheduled to apply on the resource's next restart. If a scheduled enforcement is more than seven days overdue, the status is **Enforce scheduled, stale**.
- **Could not determine**: The scan couldn't check the resource. Run the scan again to recheck it.

To fix a resource, click **Edit** to open the resource in a new browser tab, then update its configuration or enforce compliance. To narrow the list of compute resources, filter by **Owner** or **Status**.

### Cancel a scheduled enforcement

Workspace admins can cancel pending deferred enforcements on all-purpose compute:

- To cancel all pending enforcements for a policy, click **Cancel all enforcements** on the policy details page.
- To cancel the pending enforcement for a single compute resource, open the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu on that compute resource and select **Cancel pending enforcement**.

When a deferred enforcement is scheduled on a compute resource, the compute details page includes an **Update scheduled on next restart** label. Workspace admins can cancel the pending enforcement from this page by clicking the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) and then selecting **Cancel pending enforcement**.

### Enforce compliance from the compute details page

Out-of-compliance all-purpose compute resources include an **Out of compliance** label in their compute details UI. Users with CAN MANAGE permissions on the compute resource can schedule enforcement from this page by clicking the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) and then selecting **Fix compliance**.

![Policy compliance out of compliance UI](<../../_media/out_of_compliance_fc8664_89d447.png>)
