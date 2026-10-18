---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/08_Transformations_Join"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - Transformations - Join

[← Transformations - Guardrails](<07_Transformations_Guardrails.md>) · [Transformations - Limit →](<09_Transformations_Limit.md>) · section 8/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Links tables by combining input datasets based on matching column values.

| Field | Description |
| --- | --- |
| Input tables | Select the two input tables to join. To join three or more tables, expand **Advanced options**, select **Join more than two tables**, and click **Add input** for each additional table. |
| Join condition | Specify at least one join condition by selecting matching columns from two tables. Click **+ Add join expression** to add more conditions. Optional: click the arrow between two tables to add a custom join condition, then edit the AI-generated description or write SQL. With three or more inputs, each added table must define one relationship to another input. |
| Match case | When off (the default), string join keys match case-insensitively (and ignore leading and trailing white space). Turn **Match case** on to match string keys exactly. This option applies to the join keys, not to custom join conditions. |
| Join type | For two input tables, select the join type. By default, the Join operator splits its results across three outputs (see the following section). Select **Full join**, **Inner join**, **Left join**, or **Right join** to produce a single joined output instead. With three or more inputs, the operator follows the configured table relationships, uses inner joins, and produces a single joined output. |
| Output columns | Optional: select which columns to include. By default, columns from each input table are included. With two inputs, duplicate names from the right table receive a `right_` prefix. With three or more inputs, duplicate names receive a suffix based on input order, such as `_2` for the second input. |
| Custom expression columns | Optional: add custom expression columns based on the joined result. |

With two inputs, the Join operator has three outputs by default so you can branch a workflow based on join results:

| Output | Description |
| --- | --- |
| Left unmatched | Rows from the left input that have no match in the right input. |
| Matched | Rows that match across both inputs. |
| Right unmatched | Rows from the right input that have no match in the left input. |

With two inputs, selecting a specific **Join type** (full, inner, left, or right) produces a single joined output instead of the three split outputs.
