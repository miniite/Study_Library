---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_databricks/22_Read_shared_notebooks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared using Databricks-to-Databricks OpenSharing (for recipients) - Read shared notebooks

[← Use shared `FeatureSpecs` and models with automatic feature lookup](<21_Use_shared_FeatureSpecs_and_models.md>) · [overview ↑](<_index.md>) · section 22/22 of [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 22/22)** - Read tables, views, volumes, models, and notebooks shared with you over the Databricks-to-Databricks OpenSharing protocol, using Unity Catalog without a credential file.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To preview and clone shared notebook files, you can use Catalog Explorer.

**Storage limitation:** If your storage uses Private Endpoints, you cannot read shared notebooks.

**Permissions required:** Catalog owner or user with the `USE CATALOG` privilege on the catalog created from the share.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. In the left pane, expand the **Catalog** menu, find and select the catalog created from the share.
3. On the **Other assets** tab, you'll see any shared notebook files.
4. Click the name of a shared notebook file to preview it.
5. (Optional) Click the **Clone** button to import the shared notebook file to your workspace.

   1. On the **Clone to** dialog, optionally enter a **New name**, then select the workspace folder you want to clone the notebook file to.
   2. Click **Clone**.
   3. Once the notebook is cloned, a dialog pops up to let you know that it successfully cloned. Click **reveal in the notebook editor** on the dialog to view it in the notebook editor.

   See [Databricks notebooks](<../../20_Notebooks/notebooks.md>).

## Unmount a share

Unmount a share to remove the data asset from its catalog.

**Permissions required:** User with the `MANAGE` privilege on the shared catalog.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open Catalog Explorer.
2. At the top of the **Catalog** pane, click the ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) gear icon and select **OpenSharing**.

   Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared with me** tab, find and select the provider.
4. Click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) on the share row.
5. Click **Unmount share**.
6. Click **Unmount**.
