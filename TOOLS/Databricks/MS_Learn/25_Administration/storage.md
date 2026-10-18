---
id: "TOOLS/Databricks/MS_Learn/25_Administration/storage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Purge workspace storage

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/storage)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to permanently purge workspace storage in Azure Databricks, such as deleted notebook cells, entire notebooks, experiments, or cluster logs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/storage](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your organization's privacy requirements may require that you occasionally purge deleted objects like notebook cells, entire notebooks, experiments, or cluster logs.

## Purge workspace objects

You can delete workspace objects such as entire notebooks, individual notebook cells, individual
notebook comments, and experiments, but they are recoverable.

To permanently purge deleted workspace objects:

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Advanced** tab.
3. In the **Storage** section, click the **Purge** button next to **Permanently purge workspace storage**.
4. Click the **Purge** button.
5. Click **Yes, purge** to confirm.

   Warning

   Once purged, workspace objects are not recoverable.

## Purge notebook revision history

To permanently purge notebook revision history:

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Advanced** tab.
3. In the **Storage** section, next to **Permanently purge all revision history**, select the timeframe to purge. The default is **24 hours and older**.
4. Next to the timeframe, click the **Purge** button.
5. Click the **Purge** button.
6. Click **Yes, purge** to confirm.

   Warning

   Once purged, version history is not recoverable.

## Purge cluster logs

To permanently purge Spark driver logs and historical metrics snapshots for all clusters in the workspace:

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Advanced** tab.
3. Next to **Permanently purge cluster logs**, click the **Purge** button.
4. Click **Yes, purge** to confirm.

   Warning

   Once purged, cluster logs are not recoverable.
