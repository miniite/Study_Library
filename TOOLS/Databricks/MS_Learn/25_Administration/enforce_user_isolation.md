---
id: "TOOLS/Databricks/MS_Learn/25_Administration/enforce_user_isolation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/enforce-user-isolation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enforce user isolation cluster types on a workspace

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/enforce-user-isolation)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable Enforce User Isolation on a workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/enforce-user-isolation](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/enforce-user-isolation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There is a workspace setting called Enforce User Isolation that admins can enable to prevent creating or starting a cluster with the [“No isolation shared” cluster access type](<../18_Compute/configure/_index.md>) or [an equivalent legacy cluster type](https://learn.microsoft.com/en-us/azure/databricks/archive/compute/cluster-ui-preview).

Attempting to start or restart a cluster of those types will fail.

Important

There is a related [account-level admin protection setting that affects these cluster types](<no_isolation_shared.md>).

To enable Enforce User Isolation on a workspace:

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Compute** tab.
3. Click the **Enforce user isolation** toggle.

Currently-running clusters are unaffected by changes to this setting until the cluster is restarted.
