---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/use_airflow_with_jobs/01_Job_orchestration_in_a_data_pipeli"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Orchestrate Lakeflow Jobs with Apache Airflow - Job orchestration in a data pipeline

[← overview](<_index.md>) · [Airflow operators for Databricks →](<02_Airflow_operators_for_Databricks.md>) · section 1/6 of [Orchestrate Lakeflow Jobs with Apache Airflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Orchestrate Lakeflow Jobs with Apache Airflow: install and configure the Airflow Databricks integration, then deploy and run a job from an Airflow DAG.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/use-airflow-with-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Developing and deploying a data processing pipeline often requires managing complex dependencies between tasks. For example, a pipeline might read data from a source, clean the data, transform the cleaned data, and write the transformed data to a target. You also need support for testing, scheduling, and troubleshooting errors when you operationalize a pipeline.

Workflow systems address these challenges by allowing you to define dependencies between tasks, schedule when pipelines run, and monitor workflows. [Apache Airflow](https://airflow.apache.org/) is an open source solution for managing and scheduling data pipelines. Airflow represents data pipelines as directed acyclic graphs (DAGs) of operations. You define a workflow in a Python file, and Airflow manages the scheduling and execution. The Airflow Azure Databricks connection lets you take advantage of the optimized Spark engine offered by Azure Databricks with the scheduling features of Airflow.

## Requirements

- The integration between Airflow and Azure Databricks requires Airflow version 2.5.0 and later. The examples in this article are tested with Airflow version 2.6.1.
- Airflow requires Python 3.8, 3.9, 3.10, or 3.11. The examples in this article are tested with Python 3.8.
- The instructions in this article to install and run Airflow require [pipenv](https://pipenv.pypa.io/en/latest/) to create a [Python virtual environment](https://realpython.com/python-virtual-environments-a-primer/).
