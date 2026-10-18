---
id: "TOOLS/Databricks/MS_Learn/18_Compute/limitations/05_Compute_specific_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serverless compute limitations - Compute-specific limitations

[← Notebooks limitations](<04_Notebooks_limitations.md>) · [Caching limitations →](<06_Caching_limitations.md>) · section 5/7 of [Serverless compute limitations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn about the current limitations of serverless compute for notebooks and jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following compute-specific features are not supported:

- Compute policies
- Compute-scoped init scripts. To install packages or configure the Python environment, use a base environment or notebook dependencies instead. See [Configure the serverless environment](<../dependencies/_index.md>).
- Compute-scoped libraries, including custom data sources and Spark extensions. Use [notebook-scoped libraries](<../notebooks_python_libraries/_index.md>) instead.
- Instance pools
- Compute event logs
- Most Apache Spark compute configurations. For a list of supported configurations, see [Configure Spark properties for serverless notebooks and jobs](<../../22_Apache_Spark/conf.md#serverless>).
- Compute-scoped environment variables. To pass environment variables to the application code in serverless Lakeflow Jobs tasks, use the job-level environment variables feature (Beta). See [Configure environment variables for serverless jobs](<../../07_Data_Engineering/environment_variables/_index.md>). You can also use [widgets](<../../20_Notebooks/widgets/_index.md>) to create [job and task parameters](<../../07_Data_Engineering/parameters_60d125.md>).
