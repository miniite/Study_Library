---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/ai_comments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/comments/ai-comments"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add AI-generated comments to Unity Catalog objects

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/comments/ai-comments)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to add AI-generated comments to Unity Catalog objects and table columns in Catalog Explorer.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/comments/ai-comments](https://learn.microsoft.com/en-us/azure/databricks/comments/ai-comments); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page introduces AI-generated Unity Catalog object and table column comments (also known as AI-generated documentation), explains how they work, and shows how to add and edit them.

Important

Saving comments triggers an `ALTER` SQL command, which can disrupt Azure Databricks pipelines and jobs.

For details about the AI behind AI-generated comments, see [Databricks AI assistive features trust and safety](<../11_Genie/databricks_ai_trust/_index.md>).

## Supported objects

AI-generated comments are supported for the following Unity Catalog objects:

- Catalogs
- Schemas
- Tables
- Views
- materialized views
- Table columns
- Functions
- Models
- Volumes

## How do AI-generated comments work?

As an object owner or a user with permission to modify an object, you can use Catalog Explorer to view and add an AI-generated comment for objects and table columns managed by Unity Catalog. Comments are powered by a large language model (LLM) that takes into account object metadata, such as the table schema and column names.

AI-generated comments provide a quick way to help users discover data managed by Unity Catalog.

There is no workspace-level or catalog-level toggle to enable or disable AI-generated comments. Comments are generated per-object when you request them through Catalog Explorer. After Azure Databricks generates a suggested comment, you can review it and either accept it as-is or edit it before saving.

Important

AI-generated comments are intended to provide a general description of objects and table columns based on the schema. The descriptions are tuned for data in a business and enterprise context, using example schemas from several open datasets across various industries. The model was evaluated with hundreds of simulated samples to verify it avoids generating harmful or inappropriate descriptions.

AI models are not always accurate and comments must be reviewed prior to saving. Databricks strongly recommends human review of AI-generated comments to check for inaccuracies. The model should not be relied on for data classification tasks such as detecting columns with PII.

To view comments after they are added, you must have the `BROWSE` privilege on the catalog. `BROWSE` allows you to view object metadata, including comments, without requiring `USE CATALOG` or `USE SCHEMA` privileges.

AI-generated comments is a [Databricks AI assistive feature](<../11_Genie/databricks_ai.md>). For information about the models that are used to generate comment suggestions, see [Partner-powered AI features](<../11_Genie/partner_powered.md>) and [Databricks AI assistive features trust and safety](<../11_Genie/databricks_ai_trust/_index.md>).

## Add AI-generated comments

You must use Catalog Explorer to view suggested comments, edit them, and add them to objects and table columns.

**Permissions required**:

- For most objects (catalogs, schemas, tables, functions, models, and volumes): You must be the object owner or have the `MODIFY` privilege on the object.
- For views and materialized views: You must be the object owner.

### Add an AI-suggested comment to an object

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Search or browse for the object and select it.
3. In the **About this `<object>`** panel, click **AI generate**.

   ![AI generated comments button](<../_media/ai_generate_button_28a2b6_b09438.png>)

   The AI might take a moment to generate the comment.
4. Click **Accept** to accept the comment as-is, or **Edit** to modify it before you save it.

### Add an AI-suggested comment to a table column

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Search or browse for the table and select it.
3. Above the table column headings, click **AI generate**. A comment is generated for each column.
4. Click the check mark next to the column comment to accept it or close it unsaved.

### Change the default language for AI-generated comments

By default, AI-generated comments are written in the language set in your Azure Databricks workspace UI settings. You can override this using the language selector on the **AI Suggested Description** card. Your selection is saved in your browser's local storage and applies to all subsequent AI-generated comment requests across all supported entity types.

![Language selector in the AI Suggested Description overflow menu.](<../_media/ai_comments_language_selector_b7394e_5ffef3.png>)

To change the language:

1. After generating a comment, click the ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>) overflow menu icon in the top-right corner of the **AI Suggested Description** card.
2. Click ![Globe icon.](<../_media/globeicon_ff1cf4_ee5522.svg>) **Change default language**.
3. Select a language from the list.

The next time you generate a comment for any supported object, Azure Databricks uses the selected language.

### Update an AI-generated comment

The object owner or user with the `MODIFY` privilege on the object can update comments at any time, using the Catalog Explorer UI. The inline chat assistant helps edit comments, providing options to **Shorten text** or **Translate text** to a different language.

![AI-generated comment inline assistant](<../_media/ai_comments_inline_assistant_73a81b_14952d.png>)

You can also use `ALTER` or [COMMENT ON](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-comment) SQL commands.

## Privacy and security

For privacy and security FAQs, see the [privacy and security FAQs for AI assistive features](<../11_Genie/databricks_ai_trust/_index.md>).
