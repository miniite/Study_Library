---
id: "TOOLS/Databricks/MS_Learn/25_Administration/policies/05_Add_compute_to_a_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage compute policies - Add compute to a policy

[← Enforce policy compliance](<04_Enforce_policy_compliance.md>) · [overview ↑](<_index.md>) · section 5/5 of [Create and manage compute policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to use policies that restrict cluster creation capabilities for users and user groups according to a predefined set of rules.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

You must be a workspace admin to add compute to a policy.

You can apply a policy to many existing all-purpose compute resources at once from the policy's details page. Using this feature assigns the policy to each selected compute resource and updates each compute's configuration to comply with the policy.

To add compute to a policy, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu, then select **Add compute to policy**.

![Add compute to policy buttons on a policy detail page](<../../_media/add_compute_to_policy_f86a94_2b9a23.png>)

This opens the **Add compute to policy** modal, which guides you through three steps.

### Select compute

Select the all-purpose compute resources to add to the policy. The list supports search, filtering, and pagination, and your selection is kept as you page and filter. You can only select a compute resource if it is in a **Running** or **Terminated** state and does not already use a policy.

Select at least one compute resource, then click **Preview changes**.

![Modal shows compute to select to add to the policy](<../../_media/add_compute_to_policy_select_64ed6f_3a266f.png>)

### Preview changes

The **Preview** step summarizes the changes before anything is applied:

- **Compute selected** and **Will be updated** show how many compute resources you selected and how many will change. If any previews fail, **Couldn't be previewed** shows how many.
- **Fields that will change** lists each configuration field that will change, its new value, and the affected compute resources. If no changes are needed, the step shows **No configuration changes**.

![Modal previews changes that will be made to the compute](<../../_media/add_compute_to_policy_preview_333544_a7c426.png>)

Warning

If you select any running compute, applying the policy restarts the compute so the policy can take effect. The **Preview** step warns you how many running compute resources will be restarted. There is no option to skip the restart.

To continue, click **Apply policy**. To change your selection, click **Back**.

### Apply the policy

The **Apply** step applies the policy to each selected compute resource and shows a progress bar. When it finishes, a summary reports how many compute resources were **Selected**, **Attempted**, **Succeeded**, and **Failed**.

If all compute resources update successfully, the step shows a **Policy applied** confirmation. If any fail, a **Failures** section lists the affected compute and groups the errors by reason, such as an edit conflict when a compute resource was modified during the operation, or insufficient permissions.

Click **Done** to close the modal.
