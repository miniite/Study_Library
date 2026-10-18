---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/unit_testing/01_When_to_use_unit_testing_Requireme"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unit testing for pipelines - When to use unit testing + Requirements

[← overview](<_index.md>) · [Limitations →](<02_Limitations.md>) · section 1/8 of [Unit testing for pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Write and run Python unit tests for Lakeflow pipeline transformation logic using mock data to test Auto CDC, expectations, and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing](https://learn.microsoft.com/en-us/azure/databricks/ldp/unit-testing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## When to use unit testing

Typical use cases include:

- **Validating new transformation logic**: Test that your transformation produces the expected schema, row counts, aggregations, and business logic before running against production data.
- **Testing Auto CDC specifications**: Validate that your Auto CDC flow definitions correctly process change events, handling inserts, updates, deletes, and SCD (Slowly Changing Dimension) types, using mock data.
- **Testing expectations and data quality rules**: Verify that expectations fail when they should and pass when data is valid.
- **Testing across dependent tables**: Test chains of transformations (for example, bronze, silver, and gold) to validate that data flows correctly through your pipeline graph.

- **Pipeline `Owner` permission**, plus the **`USE CATALOG` and `CREATE SCHEMA` privileges** on the pipeline's default catalog. The framework needs these privileges to create the temporary test schema where tests run.

  To check or set the pipeline permission, open the pipeline and click **Share**. You must be the pipeline **`Owner`** (`IS OWNER`); `CAN RUN` and `CAN MANAGE` are not sufficient to run tests. See [Configure pipeline permissions](<../privileges.md#configure-pipeline-permissions>).

  To check or set the catalog privileges, open the catalog in [Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>), select the **Permissions** tab, and confirm you have `USE CATALOG` and `CREATE SCHEMA`. A catalog owner, a metastore admin, or a user with the `MANAGE` privilege can grant them, including with SQL:

  ```sql
  GRANT USE CATALOG, CREATE SCHEMA ON CATALOG <catalog_name> TO `<principal>`;
  ```

  For more information, see [Unity Catalog privileges reference](<../../27_Unity_Catalog/privileges_reference/_index.md>).
- Pipeline must be configured in triggered (non-continuous) mode.
- Pipeline must run on Databricks Runtime 18.1 or above. Earlier runtimes do not include the unit testing module. To check what runtime version an update ran on, query the pipeline event log. See [Runtime information](<../monitor_event_logs/_index.md>).
- Spark Connect is not supported.

Note

Test isolation covers table operations that reference a table **by name**. Operations that bypass isolation can occur both in your test code and in any pipeline code executed by the outputs you select, including its transitive dependencies. A test file that looks safe can still run a pipeline flow that reads or writes by path or connector, which acts on production data. To keep tests from affecting production data or metadata, follow these rules:

- Reference every table by name (`catalog.schema.table`), and mock all inputs by name. Do not read or write by path (`/Volumes/...`, `dbfs:/...`, `s3://...`, `abfss://...`) and do not read from connectors such as Kafka or Auto Loader. These bypass isolation and act on real production systems.
- Do not run governance or ownership statements, such as `GRANT`, `REVOKE`, `ALTER ... OWNER TO`, `SET`/`UNSET TAGS`, or `CREATE`/`DROP POLICY`. These execute against the real production securable.
- Do not create catalogs or schemas (`CREATE CATALOG`, `CREATE SCHEMA`). These reach your real Unity Catalog metastore.
- Do not run the entire pipeline if its graph includes path-based inputs, connectors, imperative writes, or other external side effects. Select only outputs whose dependencies use supported catalog-table operations and have been replaced with mock inputs.

See [Limitations](#limitations) for details.
