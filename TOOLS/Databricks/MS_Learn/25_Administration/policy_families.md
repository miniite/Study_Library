---
id: "TOOLS/Databricks/MS_Learn/25_Administration/policy_families"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-families"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Default policies and policy families

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-families)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the default compute policy families to create compute and new compute policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-families](https://learn.microsoft.com/en-us/azure/databricks/admin/clusters/policy-families); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Policies require the [Premium plan](https://databricks.com/product/pricing/platform-addons).

This article describes the default compute policies available in your workspace and explains how to use them to create custom policies.

In your workspace, four default policies are designed for four different use cases. The policies are the following:

- Personal Compute: Dedicated compute resource with minimal configuration options, designed for individual and interactive data exploration
- Shared Compute: Standard compute designed for interactive and collaborative data exploration and data analysis
- Power User Compute: Dedicated compute designed for running complex data science projects and machine learning workloads
- Job Compute: General-purpose default compute for jobs

Each policy includes rules that enforce best practices for its specific use case. Workspace admins can override or add rules to these policies.

Additionally, you can create new custom policies using these default policies by utilizing policy families. See [Use policy families to create custom policies](#families).

## Who has access to the default policies?

By default, workspace admins have access to all four policies. Non-admins only have access to the Personal Compute policy, but can be granted access to any default policy.

To edit the permissions of a default policy:

1. Click **Compute** in the workspace sidebar.
2. Click the **Policies** tab, then click the policy you want to edit.
3. In the policy overview page, click **See all permissions**.
4. Update the policy permissions, then click the **Save** button.

## Personal Compute

The Personal Compute policy is available to all users in your workspace by default (unless disabled at the account level).

The Personal Compute policy allows users to easily create a dedicated single-node compute resource with minimal configuration options. See [Manage the Personal Compute policy](<personal_compute.md>).

## Shared Compute

The Shared Compute policy allows users to create larger multi-node resources intended for multiple users to share.

Key details for this policy include:

- All-purpose compute designed for collaborative data exploration, data analysis, and machine learning workloads
- Uses the standard access mode
- Defaults to latest LTS Databricks Runtime version
- By default, the policy is only available to workspace admins. Non-admins must be granted access to this policy.

## Power User Compute

The Power User Compute policy allows users to create larger multi-node resources. The policy uses the machine learning version of the Databricks Runtime and is intended for workloads that require more compute resources than Personal Compute allows.

Key details for this policy include:

- All-purpose compute designed for running advanced, complex data science projects with dedicated resources
- Uses dedicated access mode
- Defaults to the latest Databricks Runtime ML version (not the latest LTS Databricks Runtime ML version).
- By default, the policy is only available to workspace admins. Non-admins must be granted access to this policy.

## Job Compute

The Job Compute policy allows users to create a general-purpose default compute for jobs.

Key details for this policy include:

- Job compute only
- Defaults to latest Databricks Runtime LTS version
- By default, the policy is only available to workspace admins. Non-admins must be granted access to this policy.

## Use policy families to create custom policies

A policy family is a Databricks-provided template that you can use to create custom policies. When you create a new policy, you can choose to create it in a policy family. You can select any of the default policies to be the family for your new policy.

Note

You cannot create, edit, or delete policy families.

To create a policy using policy families:

1. From the Policies dashboard, click **Create policy**.
2. Enter a name and description of the policy.
3. From the **Family** dropdown, select the policy whose definitions you want to inherit.
4. After you select a family, the policy definitions get populated automatically.
5. Add or override definitions in the policy.
6. Click **Create**.
