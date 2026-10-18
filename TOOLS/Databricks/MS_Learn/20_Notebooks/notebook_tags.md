---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/notebook_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply tags to notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-tags)

<!-- explainer:start -->
> **From Microsoft Learn** - Apply tags to Databricks notebooks to organize and categorize them, and use certification and deprecation system tags to signal trust and lifecycle status.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-tags](https://learn.microsoft.com/en-us/azure/databricks/notebooks/notebook-tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use tags to organize and categorize notebooks for easier management. Notebooks also support certification and deprecation system tags to indicate trust or lifecycle status.

For more information about tags, see [Apply tags to Unity Catalog securable objects](<../06_Data_guides/tags/_index.md>). For information about certification and deprecation, see [Flag data as certified or deprecated](<../27_Unity_Catalog/certify_deprecate_data.md>).

## Limitations

- Notebook tags do not propagate to billing.

## View tags

To view tags on a notebook:

1. Open your notebook.
2. In the right panel, click the ![Info icon.](<../_media/infoicon_a0d245_573e35.svg>) icon.
3. The **Tags** section displays all tags assigned to the notebook.

![View notebook tags.](<../_media/notebook_tags_view_b4072a_358bd0.png>)

## Add tags

You must have at least CAN EDIT permissions on a notebook to add a tag. To add a governed tag, you must also have the ASSIGN permission on the governed tag.

To add tags:

1. Open your notebook.
2. In the right panel, click the ![Info icon.](<../_media/infoicon_a0d245_573e35.svg>) icon.
3. Under **Tags**, add or update a tag:

   - If there are no tags, click **Add tags**.
   - If there are tags, click the ![Edit icon](<../_media/pencil_edit_icon_2356a2_b48961.png>) **Add/Edit tags** icon.
4. Select an existing tag **Key** and **Value** or enter a name of a new tag.

   - Tags that are governed are in the **Governed** section header and have a lock icon ![Lock icon.](<../_media/lockicon_bc1464_3ee2a7.svg>).
   - Tag keys are required. Whether a tag value is required depends on the tag key.

## Remove tags

You must have at least CAN EDIT permissions on a notebook to remove a tag.

To remove tags:

1. Open your notebook.
2. In the right panel, click the ![Info icon.](<../_media/infoicon_a0d245_573e35.svg>) icon.
3. Under **Tags**, click the ![Edit icon](<../_media/pencil_edit_icon_2356a2_b48961.png>) **Add/Edit tags** icon.
4. Click the ![Trash icon.](<../_media/trashicon_c528d4_c7b671.svg>) next to the tag you want to remove.
5. Click **Save**.
