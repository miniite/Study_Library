---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/custom_format"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/custom-format"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom format SQL statements

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/custom-format)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to customize autoformatting options in the SQL editor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/custom-format](https://learn.microsoft.com/en-us/azure/databricks/sql/user/sql-editor/custom-format); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This article explains how to customize SQL auto-formatting options in the Azure Databricks UI.

## Overview

SQL formatting improves the readability and maintainability of your queries. By standardizing indentation, keyword casing, and other stylistic preferences, a well-formatted query is easier to understand, debug, and share with your team.

In Azure Databricks, you can configure formatting options using a `.dbsql-formatter-config.json` file saved in your workspace home directory. After saving the file, your SQL code is automatically formatted based on your preferences when you run or format code in the editor or a SQL notebook.

## How to configure SQL formatting settings

To configure your personal SQL formatting options:

1. Click ![Workspace Icon](<../_media/workspace_icon_bfdcac_473078.png>) **Workspace** in the sidebar.
2. Click **Create > File**.
3. Name the file `.dbsql-formatter-config.json`.
4. Add your desired settings as key-value pairs in JSON format. See  [Formatter options](#options)
5. To apply the latest formatting settings, refresh the page.

## Example configuration file

The following example shows a valid `.dbsql-formatter-config.json` configuration.

```json
{
  "printWidth": 80,
  "indentationStyle": "spaces",
  "indentationWidth": 4,
  "keywordCasing": "uppercase",
  "shouldExpandExpressions": true
}
```

## Formatter options

The following table lists the supported configuration options.

| Option | Config file name | Allowed values | Default | Description |
| --- | --- | --- | --- | --- |
| **Print width** | `printWidth` | Any integer >= 0 | `100` | Sets the target line width for formatted code. |
| **Indentation style** | `indentationStyle` | `'spaces'`, `'tabs'` | `'spaces'` | Specifies whether to use spaces or tabs for indentation. If set, `indentationWidth` is ignored. |
| **Indentation width** | `indentationWidth` | Integer from 0 to 99 | `2` | Number of spaces used when `indentationStyle` is set to `'spaces'`. |
| **Keyword casing** | `keywordCasing` | `'uppercase'`, `'lowercase'`, `'none'` | `'none'` | Controls formatting of SQL keywords. `'none'` leaves casing unchanged. |
| **Function name casing** | `functionNameCasing` | `'uppercase'`, `'lowercase'`, `'none'` | `'none'` | Controls formatting of SQL function names. `'none'` leaves casing unchanged. |
| **Comma placement** | `commaPosition` | `'beginning'`, `'end'` | `'end'` | Controls where commas are placed in lists. |
| **Line breaks between statements** | `numNewLinesBetweenStatements` | Integer from 0 to 99 | `1` | Number of new lines inserted between statements. |
| **Line breaks between clauses** | `numNewLinesBetweenClauses` | Integer from 0 to 99 | `0` | Number of new lines inserted between clauses within a statement. |
| **Expand boolean expressions** | `shouldExpandExpressions` | `true`, `false` | `true` | Expands boolean expressions onto separate lines. |
| **Expand CASE statements** | `shouldExpandCaseStatements` | `true`, `false` | `true` | Expands each clause in a CASE statement onto its own line. |
| **Expand IN lists** | `shouldExpandInStatements` | `true`, `false` | `false` | Expands items in IN lists onto separate lines. |
| **Expand BETWEEN conditions** | `shouldExpandBetweenConditions` | `true`, `false` | `false` | Expands BETWEEN conditions onto separate lines. |
| **Break JOIN conditions** | `shouldBreakOnJoinSections` | `true`, `false` | `true` | Breaks JOIN conditions onto separate lines. |
