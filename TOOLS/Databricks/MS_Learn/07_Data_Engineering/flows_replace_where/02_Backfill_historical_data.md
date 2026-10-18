---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_replace_where/02_Backfill_historical_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Batch processing with REPLACE WHERE flows - Backfill historical data

[← Requirements + Create a REPLACE WHERE flow](<01_Requirements_Create_a_REPLACE_WHER.md>) · [Incremental refresh →](<03_Incremental_refresh.md>) · section 2/4 of [Batch processing with REPLACE WHERE flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use REPLACE WHERE flows in Lakeflow pipelines to recompute and overwrite a specific subset of a table in a batch operation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-replace-where); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To write historical or corrected rows into the target table outside scheduled refreshes, choose between two mechanisms based on where the historical data lives:

- **Predicate overrides**: Re-run the flow's source query for a one-time predicate range. Use when the historical data comes from the same source as the incremental data.
- **DML statements**: Insert into the target table directly, bypassing the flow. Use when the historical data lives in a different source than the incremental data.

### Predicate overrides

Override the REPLACE WHERE predicate for a single pipeline update without modifying the pipeline definition. Predicate overrides are one-time, apply only to the current update, and don't affect future runs.

#### Example: Initial historical load

To perform a one-time backfill of historical data when first setting up a pipeline:

```python
pipeline_id = "<pipeline-id>"
overrides = [
  {
    "flow_name": "orders_enriched",
    "predicate_override": "date BETWEEN '2020-01-01' AND '2024-12-31'",
  }
]

resp = start_update_with_replace_where(
  pipeline_id=pipeline_id,
  replace_where_overrides=overrides,
)
print(resp)
```

#### Example: Correct a column for a specific period

After updating a column definition, backfill the change for a targeted historical range:

```python
pipeline_id = "<pipeline-id>"
overrides = [
  {
    "flow_name": "orders_enriched",
    "predicate_override": "date >= date_add(current_date(), -30)",
  }
]

resp = start_update_with_replace_where(
  pipeline_id=pipeline_id,
  replace_where_overrides=overrides,
  refresh_selection=["orders_enriched"],
)
print(resp)
```

Combine multiple dimensions in a single predicate override:

```python
overrides = [
  {
    "flow_name": "orders_enriched",
    "predicate_override": "date >= date_add(current_date(), -30) AND region = 'asia'",
  }
]
```

Helper function: `start_update_with_replace_where`

Use the pipeline update API from a notebook to submit predicate overrides:

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.pipelines import StartUpdateResponse

def start_update_with_replace_where(
  pipeline_id: str,
  replace_where_overrides: list[dict],
  refresh_selection: list[str] = None,
) -> StartUpdateResponse:
  """Start a pipeline update with REPLACE WHERE predicate overrides."""
  client = WorkspaceClient()

  body = {
    "pipeline_id": pipeline_id,
    "cause": "JOB_TASK",
    "update_cause_details": {
      "job_details": {"performance_target": "PERFORMANCE"}
    },
    "replace_where_overrides": replace_where_overrides,
  }

  if refresh_selection:
    body["refresh_selection"] = refresh_selection

  res = client.api_client.do(
    "POST",
    f"/api/2.0/pipelines/{pipeline_id}/updates",
    body=body,
    headers={"Accept": "application/json", "Content-Type": "application/json"},
  )

  return StartUpdateResponse.from_dict(res)
```

### DML statements

Run DML statements directly on the target table from outside the pipeline to perform initial loads or corrections, such as loading from a legacy table:

```sql
INSERT INTO orders_enriched
SELECT *
FROM orders_enriched_legacy
WHERE date < '2025-01-01';
```

Rows inserted through DML are not subject to the REPLACE WHERE predicate and persist across scheduled refreshes unless they fall within the predicate range of a future run.

## Full refresh behavior

A full refresh of a REPLACE WHERE flow re-executes the source query using only the current predicate. Rows that were inserted by predicate overrides or DML statements outside the current predicate range are permanently deleted.

Warning

A full refresh clears all existing data and re-executes the flow using only its defined predicate. If a pipeline has been running for a year with a 7-day predicate, a full refresh results in the table containing only the last 7 days of data. All older rows are permanently deleted.

To prevent full refreshes on a table, set the table property `pipelines.reset.allowed` to `false`. See [Pipeline properties reference](<../properties/_index.md>).
