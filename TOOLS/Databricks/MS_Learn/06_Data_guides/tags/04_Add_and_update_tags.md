---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/tags/04_Add_and_update_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apply tags to Unity Catalog securable objects - Add and update tags

[← Constraints](<03_Constraints.md>) · [Drop a column with governed tags →](<05_Drop_a_column_with_governed_tags.md>) · section 4/6 of [Apply tags to Unity Catalog securable objects](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to apply tags in Unity Catalog. Tagging is useful for organizing and categorizing securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags](https://learn.microsoft.com/en-us/azure/databricks/database-objects/tags); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For registered models, you must use Catalog Explorer or the MLflow ClientAPI. See [Use tags on models](<../../15_Machine_learning/manage_model_lifecycle/_index.md>).

### Catalog Explorer

1. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar.
2. Select a [securable object](<../../27_Unity_Catalog/privileges_reference/_index.md>).
3. On the object **Overview** page, under **Tags**, add or update a tag:

   - If there are no tags, click the **Add tags** button.
   - If there are tags, click the ![Edit icon](<../../_media/pencil_edit_icon_2356a2_b48961.png>) **Add/Edit tags** icon.
4. Select an existing tag **Key** and **Value** or enter a name of a new tag.

   - Governed tags appear under the **Governed** section header and have a ![Lock icon.](<../../_media/lockicon_bc1464_3ee2a7.svg>) lock icon. Other tags appear under **Other**.
   - Show or hide system tags (marked with a ![Wrench icon.](<../../_media/wrenchicon_11c859_b06f6e.svg>) wrench icon) using the **Include system tags** toggle.
   - Tag keys are required. Whether a tag value is required depends on the tag key.

### SQL

**In Databricks Runtime 16.1 and above**, use `SET TAG` and `UNSET TAG` to manage tags on securable objects. Tagging functions and procedures requires Databricks Runtime 18.1 or above. For example:

```sql
SET TAG ON CATALOG catalog `cost_center` = `hr`;

UNSET TAG ON CATALOG catalog cost_center;
```

See [SET TAG](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-set-tag) and [UNSET TAG](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-unset-tag).

**In Databricks Runtime 13.3 and above**, use the `ALTER <object>` SQL command with `SET TAGS` or `UNSET TAGS` to manage tags on securable objects. For example:

```sql
-- Add the governed tag to ssn column
ALTER TABLE abac.customers.profiles
ALTER COLUMN SSN
SET TAGS ('pii' = 'ssn');
```

See [DDL statements](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/#ddl-statements) for a list of available Data Definition Language (DDL) commands and their syntax.
