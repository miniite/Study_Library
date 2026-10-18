---
id: "TOOLS/Databricks/MS_Learn/25_Administration/deletion_vectors"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/deletion-vectors"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Auto-enable deletion vectors

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/deletion-vectors)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure options for creating new tables with deletion vectors.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/deletion-vectors](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/deletion-vectors); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use this workspace setting to configure whether new Delta tables are created with deletion vectors enabled by default.

This setting applies to all tables created using Databricks SQL warehouses and clusters running Databricks Runtime 14.0 and above.

Databricks recommends using deletion vectors for all tables except for those used in workloads with incompatible Databricks Runtime versions or external Delta clients. See [Deletion vectors in Databricks](<../21_Tables/deletion_vectors.md>).

Tables with deletion vectors enabled automatically leverage predictive I/O for updates in Photon-enabled clusters. See [Use predictive I/O to accelerate updates](<../21_Tables/predictive_io.md#updates>).

To manage this setting:

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Advanced** tab.
3. Select your desired behavior from the dropdown next to **Auto-Enable Deletion Vectors**.
4. Click **Save**.

## What are the available options?

You can choose from the following options:

| Option | Effect |
| --- | --- |
| **Default** | Varies by workspace. See [What is the default setting for auto-enable deletion vectors?](#default) |
| **New UC managed and Databricks SQL tables** | Enable deletion vectors on all new Delta tables managed by Unity Catalog or created in Databricks SQL, or new materialized views or streaming tables. |
| **All new tables** | Enable deletion vectors on all new Delta tables. |
| **Disabled** | Do not automatically enable deletion vectors. |

Note

You must restart any running compute to apply changes to this setting.

## What is the default setting for auto-enable deletion vectors?

The default value for the **Auto-Enable Deletion Vectors** setting varies by region. Databricks encourages admins to manually configure one of the explicit choices.

Databricks is actively rolling out this setting to all workspaces. Check the workspace admin UI to see the current value in your workspace.

Workspaces still in the introductory period have this featured disabled by default.

After the rollout is complete, all workspaces will see the behavior associated with the **Default** option changes from **Disabled** to **All new tables**. To avoid having this change automatically applied to your workspaces, select an option other than **Default**.

Databricks recommends selecting **Disabled** if you read newly created tables using clients that don't support deletion vectors. See [Client compatibility](<../21_Tables/deletion_vectors.md#compatibility>).
