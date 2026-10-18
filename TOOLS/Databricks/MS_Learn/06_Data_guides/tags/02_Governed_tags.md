---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/tags/02_Governed_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply tags to Unity Catalog securable objects - Governed tags

[← Supported securable objects](<01_Supported_securable_objects.md>) · [Constraints →](<03_Constraints.md>) · section 2/6 of [Apply tags to Unity Catalog securable objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to apply tags in Unity Catalog. Tagging is useful for organizing and categorizing securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags](https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Governed tags are account-level tags with enforced rules for consistency and control. Using governed tags, you define the allowed keys and values and control which users and groups can assign them to objects. This ensures tags are applied consistently and conform to organizational standards, giving centralized control over classification, compliance, and operations.

Governed tags:

- Can only be assigned or modified by users or groups with the appropriate permissions.
- Must use values defined in the associated tag policy.
- Are marked in UI with a lock ![Lock icon.](<../../_media/lockicon_bc1464_3ee2a7.svg>).

  ![Tag assignment dialog with Governed and Other sections in the key dropdown.](<../../_media/assign_governed_tags_c21843_d53c0c.png>)

If you create a governed tag with the same key as tags that are already assigned to objects, all existing tag assignments with that key automatically become governed. See [Governing existing tag assignments](<../../27_Unity_Catalog/manage_governed_tags.md#govern-existing-tags>).

If a governed tag is deleted, the associated tags become ungoverned. The tags remain on objects, but anyone can assign or modify them without requiring permissions. Users with the right privileges can continue creating and assigning tags that are not governed.

For more information, see [Governed tags](<../../27_Unity_Catalog/governed_tags/_index.md>).

To assign governed tags to Unity Catalog tables and volumes at scale, you can automate tag assignment instead of tagging assets one at a time. Tell Genie your criteria for certifying or deprecating assets, preview the results with a dry run, then enable the automation to tag safely on a schedule. See [Automate tag assignment](<../../27_Unity_Catalog/automate_tag_assignment/_index.md>) (beta).

### System tags

System tags are a special type of **governed tag** that are predefined by Azure Databricks. System tags have a few distinct characteristics:

- System tag definitions (keys and values) are predefined by Azure Databricks.
- Users cannot modify or delete system tag keys or values.
- Users can control who is allowed to assign or unassign system tags through governed tag permission settings.
- A wrench ![Wrench icon.](<../../_media/wrenchicon_11c859_b06f6e.svg>) is displayed next to the tag. When assigning tags, you can show or hide system tags using the **Include system tags** toggle.

  ![Tag assignment dialog with system tags.](<../../_media/assign_governed_tags_highlight_system_ta_d90c60.png>)

System tags are designed to support standardized tagging across organizations, particularly for use cases like data classification, ownership, or lifecycle tracking. By using predefined, governed tag definitions, system tags help enforce consistency without requiring users to manually define or manage tag structures.

## Requirements

To add tags to Unity Catalog securable objects, you must own the object or have all of the following privileges:

- `APPLY TAG` on the object
- `USE SCHEMA` on the object's parent schema
- `USE CATALOG` on the object's parent catalog

To add a governed tag to Unity Catalog securable objects, you must also have the ASSIGN permission on the governed tag. See [Manage permissions on governed tags](<../../27_Unity_Catalog/manage_permissions.md>).
