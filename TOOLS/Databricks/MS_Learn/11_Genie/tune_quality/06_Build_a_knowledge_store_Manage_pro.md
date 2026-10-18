---
id: "TOOLS/Databricks/MS_Learn/11_Genie/tune_quality/06_Build_a_knowledge_store_Manage_pro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tune Genie Agent quality - Build a knowledge store - Manage prompt matching

[← Build a knowledge store - Prompt matching overview](<05_Build_a_knowledge_store_Prompt_mat.md>) · [Build a knowledge store - Define join relationships →](<07_Build_a_knowledge_store_Define_joi.md>) · section 6/10 of [Tune Genie Agent quality](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Improve Genie Agent accuracy with example SQL queries, Unity Catalog functions, plain-text instructions, and knowledge store snippets (100 instructions plus 200 knowledge store snippets per agent).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality](https://learn.microsoft.com/en-us/azure/databricks/genie-agents/tune-quality); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Control which columns provide format assistance and entity matching to optimize Genie's understanding of your data. Prompt matching is enabled by default for all Genie Agents.

#### Manage format assistance

Format assistance is automatically applied when you add tables to a Genie Agent.

To turn off format assistance for a column:

1. Click **Configure > Sources** in your Genie Agent.
2. Click a table name to view its columns.
3. Click the ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) pencil icon next to the column name.
4. Click **Advanced**.
5. Turn **Format assistance** off.

This action also automatically disables entity matching for that column. If necessary, use this setting to turn **Format assistance** back on.

#### Configure entity matching

Genie generates responses using your prompt, relevant table metadata, prompt matching capabilities, error signals, and any input code or queries. When a column has entity matching enabled, Genie leverages the stored values to match user prompts to actual data more accurately. This produces more reliable SQL queries. Entity matching significantly improves Genie's accuracy, especially when combined with clear example queries and well-crafted instructions. See [Curate an effective Genie Agent](<../best_practices.md>) for more guidance.

Genie prevents you from enabling entity matching on tables with [row filters or column masks](<../../27_Unity_Catalog/filters_and_masks/_index.md>). However, agent authors must disable entity matching for views that reference tables with row filters or column masks, or for [dynamic views](<../../06_Data_guides/dynamic.md>).

Entity matching only supports string columns. The following list includes examples of the types of data that work well with entity matching:

- State or country codes
- Product categories
- Status codes
- Department names

To enable entity matching, **Format assistance** must be turned on. Then, use the following steps:

1. Click **Configure > Sources** in your Genie Agent.
2. Click a table name to view its columns.
3. Click the ![Pencil icon.](<../../_media/pencilicon_117838_43d742.svg>) pencil icon next to the column name.
4. Click **Advanced**.
5. Turn **Entity matching** on.
6. To disable entity matching for a column, turn **Entity matching** off.

![A string column with the value dictionary button on the right.](<../../_media/add_values_61341a_a87e50.png>)

Note

When users filter on a column with entity matching enabled, the filter displays as an editable drop-down menu populated with the column's stored values.

#### Refresh or remove prompt matching data

Refreshing prompt matching data updates a column's stored values. Refresh values if:

- New values have been added to the column.
- The format of existing values has changed.

To refresh prompt matching data, click ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) the kebab menu in the column view, then **Refresh prompt matching**.

![Refresh values or remove values options in the UI](<../../_media/refresh_remove_values_c17aa8_6a81aa.png>)
