---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/runs/04_Delete_runs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View training results with MLflow runs - Delete runs

[← Download runs](<03_Download_runs.md>) · [Restore runs →](<05_Restore_runs.md>) · section 4/6 of [View training results with MLflow runs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to use MLflow runs to view and analyze the results of a model training experiment, and how to manage and organize runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs](https://learn.microsoft.com/en-us/azure/databricks/mlflow/runs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can delete runs from the experiment details page following these steps:

1. In the experiment, select one or more runs by clicking in the checkbox to the left of the run.
2. Click **Delete**.
3. If the run is a parent run, decide whether you also want to delete descendant runs. This option is selected by default.
4. Click **Delete** to confirm. Deleted runs are saved for 30 days. To display deleted runs, select **Deleted** in the State field.

### Bulk delete runs based on the creation time

You can use Python to bulk delete runs of an experiment that were created prior to or at a UNIX timestamp.
Using Databricks Runtime 14.1 or later, you can call the `mlflow.delete_runs` API to delete runs and return the number of runs deleted.

The following are the `mlflow.delete_runs` parameters:

- `experiment_id`: The ID of the experiment containing the runs to delete.
- `max_timestamp_millis`: The maximum creation timestamp in milliseconds since the UNIX epoch for deleting runs. Only runs created prior to or at this timestamp are deleted.
- `max_runs`: Optional. A positive integer that indicates the maximum number of runs to delete. The maximum allowed value for max\_runs is 10000. If not specified, `max_runs` defaults to 10000.

```python
import mlflow

# Replace <experiment_id>, <max_timestamp_ms>, and <max_runs> with your values.
runs_deleted = mlflow.delete_runs(
  experiment_id=<experiment_id>,
  max_timestamp_millis=<max_timestamp_ms>,
  max_runs=<max_runs>
)
# Example:
runs_deleted = mlflow.delete_runs(
  experiment_id="4183847697906956",
  max_timestamp_millis=1711990504000,
  max_runs=10
)
```

Using Databricks Runtime 13.3 LTS or earlier, you can run the following client code in a Azure Databricks Notebook.

```python
from typing import Optional

def delete_runs(experiment_id: str,
                max_timestamp_millis: int,
                max_runs: Optional[int] = None) -> int:
    """
    Bulk delete runs in an experiment that were created prior to or at the specified timestamp.
    Deletes at most max_runs per request.

    :param experiment_id: The ID of the experiment containing the runs to delete.
    :param max_timestamp_millis: The maximum creation timestamp in milliseconds
                                 since the UNIX epoch for deleting runs. Only runs
                                 created prior to or at this timestamp are deleted.
    :param max_runs: Optional. A positive integer indicating the maximum number
                     of runs to delete. The maximum allowed value for max_runs
                     is 10000. If not specified, max_runs defaults to 10000.
    :return: The number of runs deleted.
    """
    from mlflow.utils.databricks_utils import get_databricks_host_creds
    from mlflow.utils.request_utils import augmented_raise_for_status
    from mlflow.utils.rest_utils import http_request

    json_body = {"experiment_id": experiment_id, "max_timestamp_millis": max_timestamp_millis}
    if max_runs is not None:
        json_body["max_runs"] = max_runs
    response = http_request(
        host_creds=get_databricks_host_creds(),
        endpoint="/api/2.0/mlflow/databricks/runs/delete-runs",
        method="POST",
        json=json_body,
    )
    augmented_raise_for_status(response)
    return response.json()["runs_deleted"]
```

See the Azure Databricks Experiments API documentation for parameters and return value specifications for [deleting runs based on creation time](https://docs.databricks.com/api/workspace/experiments/deleteruns).
