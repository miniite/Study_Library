---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/automate/04_Get_started_with_the_Databricks_RE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/automate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate job creation and management - Get started with the Databricks REST API

[← Get started with the Databricks SDK](<03_Get_started_with_the_Databricks_SD.md>) · [View jobs as code →](<05_View_jobs_as_code.md>) · section 4/5 of [Automate job creation and management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Automate Lakeflow Jobs creation and management with the Databricks CLI, the Databricks SDKs, and the REST API, and view existing jobs as code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/automate](https://learn.microsoft.com/en-us/azure/databricks/jobs/automate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Databricks recommends using the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) and a [Databricks SDK](<../../23_Developers/sdks.md>), unless you are using a programming language that does not have a corresponding Databricks SDK.

The following example makes a request to the Databricks REST API to retrieve details for a single job. It assumes the `DATABRICKS_HOST` and `DATABRICKS_TOKEN` environment variables have been set as described in [Perform personal access token authentication](<../../23_Developers/pat/_index.md>).

```bash
$ curl --request GET "https://${DATABRICKS_HOST}/api/2.2/jobs/get" \
     --header "Authorization: Bearer ${DATABRICKS_TOKEN}" \
     --data '{ "job": "11223344" }'
```

For information on using the Databricks REST API see the [Databricks REST API reference documentation](https://docs.databricks.com/api/workspace/introduction).
