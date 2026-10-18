---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_version_history"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-version-history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Version history in Databricks notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-version-history)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks notebooks keep a version history so you can view, describe, restore, and delete previous snapshots, and clear the history.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-version-history](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-version-history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks notebooks maintain a history of notebook versions, allowing you to view and restore previous snapshots of a notebook. You can perform the following actions on versions: add descriptions, restore and delete versions, and clear version history.

You can also [sync your work in Databricks with a remote Git repository](<../23_Developers/repos.md>).

## View version history

To access notebook versions, click ![version history icon](<../_media/history_icon_646aa4_feb013.svg>) in the right sidebar. The notebook version history appears.

## Add a description

To add a description to the latest version:

1. Click the version.
2. Click **Save now**.

   ![Click save now to add a version description.](<../_media/version_history_save_now_02f64f_99b3f0.png>)
3. In the **Save version** dialog, enter a version description.

   ![Save version description.](<../_media/save_version_description_a606bf_329599.png>)
4. Click **Save**. The notebook version is saved with the entered description.

## Restore a version

To restore a version:

1. Click the version.
2. Click **Restore this version**.

   ![Restore version](<../_media/restore_version_a760f4_467ce6.png>)
3. Click **Confirm**. The selected version becomes the latest version of the notebook.

## Delete a version

To delete a version entry:

1. Click the version.
2. Click the trash icon ![Trash](<../_media/trash_icon_0e2a4a_62d2d7.png>).

   ![Delete version](<../_media/delete_version_41de28_8de17d.png>)
3. Click **Yes, erase**. The selected version is deleted from the history.

## Clear version history

The version history can't be recovered after you clear it.

To clear the version history for a notebook:

1. Under **Version history**, click **Clear history**.
2. Click **Yes, clear**. The notebook version history is cleared.

## Side-by-side diff in version history

When you display previous notebook versions, the editor displays side-by-side diffs with color highlighting.

![Show the notebook version history diffs.](<../_media/versions_diff_122a83_139f6b.png>)
