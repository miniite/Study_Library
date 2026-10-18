---
id: "TOOLS/Databricks/MS_Learn/18_Compute/configure/01_Create_a_new_all_purpose_compute_r"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/configure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compute configuration reference - Create a new all-purpose compute resource

[← overview](<_index.md>) · [Performance settings →](<02_Performance_settings.md>) · section 1/10 of [Compute configuration reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn about the compute configuration settings available in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/configure](https://learn.microsoft.com/en-us/azure/databricks/compute/configure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a new all-purpose compute resource:

1. In the workspace sidebar, click **Compute**.
2. Click the **Create compute** button.
3. Configure the compute resource.
4. Click **Create**.

You new compute resource will automatically start spinning up and be ready to use shortly.

## Compute policy

Policies are a set of rules used to limit the configuration options available to users when they create compute resources. If a user doesn't have the **Unrestricted cluster creation** entitlement, then they can only create compute resources using their granted policies.

To create compute resources according to a policy, select a policy from the **Policy** drop-down menu.

By default, all users have access to the **Personal Compute** policy, allowing them to create single-machine compute resources. If you need access to Personal Compute or any additional policies, reach out to your workspace admin.
