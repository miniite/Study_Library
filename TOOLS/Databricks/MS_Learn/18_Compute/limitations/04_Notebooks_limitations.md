---
id: "TOOLS/Databricks/MS_Learn/18_Compute/limitations/04_Notebooks_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serverless compute limitations - Notebooks limitations

[← Streaming limitations](<03_Streaming_limitations.md>) · [Compute-specific limitations →](<05_Compute_specific_limitations.md>) · section 4/7 of [Serverless compute limitations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn about the current limitations of serverless compute for notebooks and jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Scala and R are not supported in notebooks.
- JAR libraries are not supported in notebooks. For workarounds, see [Best practices for serverless compute](<../best_practices/_index.md>). JAR tasks in jobs are supported. See [JAR task for jobs](<../../07_Data_Engineering/jar.md>).
- Notebook-scoped libraries are not cached across development sessions.
- Sharing TEMP tables and views when sharing a notebook among users is not supported.
- [Autocomplete and Variable Explorer](<../../20_Notebooks/notebooks_code/_index.md>) for dataframes in notebooks are not supported.
- By default, new notebooks are saved in `.ipynb` format. If your notebook is saved in source format, serverless metadata might not be captured correctly, and some features might not function as expected.
- Notebook tags are not supported. Use [serverless usage policies](<../../25_Administration/budget_policies.md>) to tag serverless usage.

## Job limitations

- Task logs are not isolated per task run. Logs will contain the output from multiple tasks.
- Task libraries are not supported for notebook tasks. Use notebook-scoped libraries instead. See [Notebook-scoped Python libraries](<../notebooks_python_libraries/_index.md>).
- By default, serverless jobs have no query execution timeout. You can set an execution timeout for job queries using the `spark.databricks.execution.timeout` property. For more details, see [Configure Spark properties for serverless notebooks and jobs](<../../22_Apache_Spark/conf.md#serverless>).
- Serverless compute has a maximum runtime of 7 days. Runs that exceed 7 days are terminated by the platform and are not retried. To run workloads longer than 7 days, break them into smaller runs or use classic compute.
