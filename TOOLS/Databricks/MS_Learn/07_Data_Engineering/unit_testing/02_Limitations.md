---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unit_testing/02_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unit testing for pipelines - Limitations

[← When to use unit testing + Requirements](<01_When_to_use_unit_testing_Requireme.md>) · [Testing APIs →](<03_Testing_APIs.md>) · section 2/8 of [Unit testing for pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Write and run Python unit tests for Lakeflow pipeline transformation logic using mock data to test Auto CDC, expectations, and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing](https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

Some operations bypass test isolation and can act on real production data or metadata. Review the following limitations before you run tests.

### Test isolation is by table name only

- **Do not read or write by path or connector.** Isolation redirects only operations that reference a table by name (for example, `spark.read.table("catalog.schema.table")` or `df.write.saveAsTable("catalog.schema.table")`). Operations addressed by a path or through a connector bypass isolation and act directly on real production systems:

  - **Writing by path** (for example, `df.write.save("/Volumes/...")`, a `dbfs:/` path, or a cloud or external-location path such as `s3://...` or `abfss://...`) writes to real production storage and can overwrite production data.
  - **Reading by path** (for example, `spark.read.load(path)` or `spark.read.format("delta").load(path)`) returns real production data instead of your mock.
  - **Reading from a connector** connects to the real production source. This includes **Kafka** (reads from the real brokers) and **Auto Loader** (`cloudFiles`, which reads from the real cloud storage path). Neither is redirected to your mock data.
- **Do not use the `event_log()` table-valued function from a pipeline unit test.** In test mode, `event_log()` is not redirected to your test run's event log. It can return the production or previously registered event log, so assertions against it might read production data. In unit tests, the event log is returned as a DataFrame by the run, already filtered to that run. Use `status.event_log` to access the results. It remains readable after the test schema is dropped. It can be `None` (for example, if the event-log table name cannot be resolved), so check it before querying:

  ```python
  status = test_pipeline.run(test_spark, set(["catalog.schema.table"]))
  assert status.event_log is not None
  flow_progress = status.event_log.filter("event_type = 'flow_progress'")
  ```

  To assert across every run in the test rather than a single run, use `test_pipeline.event_log`. See [Testing APIs](#testing-apis) for the full set of properties a run returns.

  Do not assert `status.is_success` before reading the event log if your goal is to diagnose a failed update. The event log is often what you inspect to understand why an update failed.

### Governance and DDL operations

- **Catalog, schema, permission, ownership, tag, and policy mutations are unsupported.** This includes `CREATE`/`DROP`/`ALTER CATALOG`, `CREATE`/`DROP`/`ALTER SCHEMA` (including `SET MANAGED LOCATION`), `GRANT`/`REVOKE`, `ALTER ... OWNER TO`, `SET`/`UNSET TAGS`, and `CREATE`/`DROP POLICY`. Some SQL forms executed through `test_spark` are rejected as defense in depth; other forms, or the same operations invoked through direct APIs, can reach real production objects. Do not rely on these guards as an isolation boundary. Keep these statements out of your test code and out of any pipeline code executed by the selected outputs.

### Operational limitations

- **Concurrent execution is unsupported**: Running a test and a pipeline update at the same time is not supported, and the system does not prevent it. There is no coordination between the two, so running them concurrently can contend for resources, severely degrading the performance of your production update or causing the test to fail to start. Do not start a test while the pipeline is running an update (or start an update while a test is running); wait for any in-progress update to finish before running tests.
- **Temporary schemas after abnormal termination**: Each test run creates a temporary schema (named `redirecting_<id>`) in the pipeline's default catalog and drops it automatically when the run finishes. If a run ends abnormally (for example, the compute is lost mid-run), the temporary schema can be left behind, holding the run's mock and output tables. It does not affect production data. To reclaim storage, manually drop any leftover schemas whose names begin with `redirecting_` in the pipeline's default catalog.
- **Test runs consume compute**: Test runs execute on the pipeline's compute and are billed as normal pipeline updates. There is no separate metering for test runs.
- **Full refresh is not supported**: Only selective refresh is available. `test_pipeline.run()` refreshes the outputs you select (or all outputs when you pass no selection); full refresh and full-refresh selection are not implemented.

### Authoring and fidelity limitations

- **Editor-only execution**: Tests must be run from the web-based Lakeflow Pipelines Editor.
- **Python tests only**: Tests must be written in Python. You can test SQL pipelines, but the tests themselves must be written in Python.
- **Governance fidelity**: Mock data does not inherit row filters or column masks defined on the production tables it replaces. Test results reflect the mock inputs exactly as you provide them and can differ from how the same query behaves on governed production data.

## Step 1: Update pipeline settings

Configure the pipeline to run in triggered mode.

1. In the UI, open your pipeline and click **Settings**.
2. Set **Pipeline mode** to **Triggered** (do not use Continuous).

Alternatively, edit the pipeline settings JSON directly:

```json
"continuous": false
```

## Step 2: Create a test file

In the Lakeflow Pipelines Editor, click the **+** (add) button and select **Test**. This creates a test file (and the `tests` folder, if it does not already exist) that is not included in your pipeline source code. You don't need to create the `tests` folder yourself.

![Add pipeline assets menu showing the Test option to create a pytest file.](<../../_media/ldp_unit_testing_add_test_file_menu_e47a_c70bd5.png>)

## Step 3: Generate tests

Genie Code can generate test scaffolding:

- Inside the test file, click the **Generate tests** button.

  ![Empty test file with the Generate tests button.](<../../_media/ldp_unit_testing_empty_test_file_dab3ba_a71375.png>)
- Alternatively, use `/tests` inside Genie Code.

  

Use Genie Code to generate boilerplate, then customize for your edge cases.

Alternatively, you can write the test code yourself. Add the following imports to the top of each test file:

```python
import pytest
from pyspark.pipelines.testing import TestPipeline, test_spark

test_pipeline = TestPipeline.active()
```

## Step 4: Run tests

Run tests from the Lakeflow Pipelines Editor:

- Click the ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) (play) button in the gutter next to a test function to run an individual test.
- Click **Run tests in file** at the top of the test file to run all tests in that file.

Test results (success or failure) appear in the Editor lower panel. Review assertion errors to debug failures.
