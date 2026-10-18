---
id: "TOOLS/Databricks/MS_Learn/23_Developers/oauth_federation_policy/02_Best_practices_for_service_princip"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a federation policy - Best practices for service principal federation policies

[← Workload identity federation](<01_Workload_identity_federation.md>) · [Account-wide token federation →](<03_Account_wide_token_federation.md>) · section 2/4 of [Configure a federation policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to create and configure an OAuth token federation policy for Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-policy](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/oauth-federation-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each service principal supports a maximum of 20 federation policies. This limit is consistent with other standard industry implementations and cannot be increased. Follow these guidelines to avoid reaching that limit.

### Map one external identity per service principal

Create a dedicated service principal for each distinct external workload identity. Multiple federation policies on a single service principal are appropriate only when the same logical identity authenticates through different identity providers. For example, a workload that runs in both GitHub Actions and Azure DevOps needs two policies, one per provider, on the same service principal.

Don't use multiple policies to map different workloads (such as separate Kubernetes pods per region) to a single service principal. Instead, create a separate service principal for each workload. This preserves audit log attribution and lets you revoke access for one workload without affecting others.

### Streamline permissions with groups

When multiple service principals need the same permissions, add them as members of a Azure Databricks group and assign permissions to the group. See [Identity best practices](<../../25_Administration/best_practices/_index.md>).

### Use the `subject_claim` property for alternative claims

By default, Azure Databricks uses the `sub` claim from the identity token to identify the workload. If your identity provider doesn't use the `sub` claim as a stable workload identifier, set the `subject_claim` property to the claim name your provider uses. For an example, see the CircleCI configuration in [Example Databricks service principal federation policies](#example-fed-policies). .
