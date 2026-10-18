---
id: "TOOLS/Databricks/MS_Learn/11_Genie/tune_quality/04_Build_a_knowledge_store_Manage_kno"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune Genie Agent quality - Build a knowledge store - Manage knowledge store metadata

[← Build a knowledge store - What is a knowledge store?](<03_Build_a_knowledge_store_What_is_a.md>) · [Build a knowledge store - Prompt matching overview →](<05_Build_a_knowledge_store_Prompt_mat.md>) · section 4/10 of [Tune Genie Agent quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Improve Genie Agent accuracy with example SQL queries, Unity Catalog functions, plain-text instructions, and knowledge store snippets (100 instructions plus 200 knowledge store snippets per agent).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Teach Genie about the data in your agent by providing local table and column descriptions and adding column synonyms that align with common business terms. Simplify datasets by hiding unnecessary or duplicate columns to keep Genie focused.

These practices improve usability for users who do not have direct permissions on the underlying tables, and they also support quicker iterations when updating instruction versions.

To access table metadata, click **Configure > Sources** in your Genie Agent. Then click a table name to view its metadata and columns.

#### View columns

Click a table name to see an overview of the column names and details. The following example shows a sample from a table named `accounts`.

![Table overview showing the metadata description and column details as described below.](<../../_media/view_columns_a9cf95_f3a521.png>)

- **Description:** Genie uses metadata to understand your data and generate accurate responses. The default table description shows the Unity Catalog metadata associated with your data asset. Edit this description to add specific directions that help Genie author SQL for your agent. Click **Reset** to restore the Unity Catalog description.
- **Columns:** Column names and descriptions are included in the column list. Each column is labeled with tags that show whether it includes **Format assistance** or **Entity matching**. See  [Prompt matching overview](#prompt-matching-overview).

#### Hide or show relevant columns

Hiding a column removes it from the Genie Agents's context, so Genie won't reference it when generating SQL or answering questions. This is useful for excluding unnecessary, duplicate, or potentially confusing columns so that Genie stays focused on the data that matters. Hiding a column doesn't affect the underlying data or Unity Catalog permissions. The column still exists in the table and remains visible to users with direct table access.

Columns can be managed individually or in bulk. Use the following instructions to hide or show columns.

- **Hide a single column**: Click the ![Eye icon](<../../_media/eye_icon_0c05cb_0d91b4.png>) next to the column name.
- **Hide multiple columns**:
  - Select the checkboxes for the columns you want to hide.
  - From the **Actions** menu, select **Hide selected columns**.
- **Undo changes**: Repeat the same steps to show a column that was hidden.

#### Edit column metadata

You can customize the following for each column:

- **Description**: Agent-specific column descriptions that enhance Genie's understanding.
- **Synonyms**: Business terms and keywords that help match user language to column names.
- **Advanced settings**: Prompt matching controls.
  - **Format assistance**: Turn sampling of representative values on or off.
  - **Entity matching**: Enable or disable entity matching for categorical columns.

To edit column metadata:

1. Click the ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) pencil icon next to a column name.
2. Edit the description and synonyms for the column.
3. If necessary, click **Advanced settings** to open prompt matching controls.
4. Click **Save** to keep your changes and close the dialog.
