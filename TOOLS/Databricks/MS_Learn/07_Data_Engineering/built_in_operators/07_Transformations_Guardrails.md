---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/built_in_operators/07_Transformations_Guardrails"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Built-in operators in Lakeflow Designer - Transformations - Guardrails

[← Transformations - Filter](<06_Transformations_Filter.md>) · [Transformations - Join →](<08_Transformations_Join.md>) · section 7/16 of [Built-in operators in Lakeflow Designer](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/16)** - Lakeflow Designer built-in operators for sources, outputs, AI functions, transforms (aggregate, filter, join, pivot, SQL, Python), and canvas organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators](https://learn.microsoft.com/en-us/azure/databricks/designer/built-in-operators); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Validates incoming data against an ordered list of checks and separates rows that pass from rows that fail.

| Field | Description |
| --- | --- |
| Checks | Add **Required columns**, **Row count**, **Not null**, **Unique**, **Accepted values**, **Disallowed values**, **Value range**, **Regex match**, or **Expression** checks. |
| When a check fails | Choose one of three options to control output and downstream behavior. |

- **Warn and continue with passed rows**:
  - Downstream execution continues.
  - Rows that pass every enabled check are sent to **Passed**.
  - Rows that fail at least one enabled check are sent to **Failed**.
  - **Errors** contains one row for each failed check, including its type, severity, and message.
- **Warn and block passed output**:
  - If a check fails, downstream execution continues, but **Passed** contains no rows.
  - **Failed** still contains the failed rows, and **Errors** still contains the failure details.
  - Use this option to prevent downstream processing of passing rows while allowing downstream handling of **Failed** and **Errors**.
- **Fail the workflow**:
  - If a check fails, execution stops before downstream operators run.
  - They do not receive the **Passed**, **Failed**, or **Errors** outputs.
  - In a scheduled job, the run is marked as failed, which can trigger configured failure handling such as [job notifications](<../notifications.md>).

When you preview the Guardrails operator itself, you can still inspect all three outputs in **Fail the workflow** mode.

To persist rows from an output in either warning mode, connect it to an Output operator.
