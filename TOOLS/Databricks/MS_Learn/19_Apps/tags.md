---
id: "TOOLS/Databricks/MS_Learn/19_Apps/tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply tags to Databricks apps

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/tags)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to apply tags to Databricks apps for organization and management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/tags](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use tags to organize and categorize Databricks apps for easier management. Databricks Apps also support certification and deprecation system tags to indicate trust or lifecycle status.

For more information about tags, see [Apply tags to Unity Catalog securable objects](<../06_Data_guides/tags/_index.md>). For information about certification and deprecation, see [Flag data as certified or deprecated](<../27_Unity_Catalog/certify_deprecate_data.md>).

## Limitations

- You cannot search for Databricks apps by tag.
- Tags on Databricks apps do not propagate to billing.

## View tags

To view tags on an app:

1. Open your app.
2. In the right panel, the **Tags** section displays all tags assigned to the app.

## Add tags

You must have at least CAN MANAGE permissions on an app to add a tag. To add a governed tag, you must also have the ASSIGN permission on the governed tag.

To add tags:

1. Open your app.
2. In the right panel, under **Tags**, add or update a tag:

   - If there are no tags, click **Add tags**.
   - If there are tags, click the ![Edit icon](<../_media/pencil_edit_icon_2356a2_b48961.png>) **Add/Edit tags** icon.
3. Select an existing tag **Key** and **Value** or enter a name of a new tag.

   - Tags that are governed are in the **Governed** section header and have a lock icon ![Lock icon.](<../_media/lockicon_bc1464_3ee2a7.svg>).
   - Tag keys are required. Whether a tag value is required depends on the tag key.

## Remove tags

You must have at least CAN MANAGE permissions on an app to remove a tag.

To remove tags:

1. Open your app.
2. In the right panel, under **Tags**, click the ![Edit icon](<../_media/pencil_edit_icon_2356a2_b48961.png>) **Add/Edit tags** icon.
3. Click the ![Trash icon.](<../_media/trashicon_c528d4_c7b671.svg>) next to the tag you want to remove.
4. Click **Save**.
