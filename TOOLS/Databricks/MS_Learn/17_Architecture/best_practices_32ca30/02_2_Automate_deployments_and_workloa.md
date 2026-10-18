---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_32ca30/02_2_Automate_deployments_and_workloa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for operational excellence - 2. Automate deployments and workloads

[← 1. Optimize build and release processes](<01_1_Optimize_build_and_release_proce.md>) · [3. Manage capacity and quotas →](<03_3_Manage_capacity_and_quotas.md>) · section 2/4 of [Best practices for operational excellence](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Best practices for operational excellence on Azure Databricks: automate build and release, standardize workspaces, manage capacity, and monitor operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Use infrastructure as code (IaC) for deployments and maintenance

Infrastructure as code (IaC) enables developers and operations teams to automatically manage, monitor, and provision resources, instead of manually configuring hardware devices, operating systems, applications, and services.

HashiCorp Terraform is a popular open source tool for creating a secure and predictable cloud infrastructure across several cloud providers. The [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) manages Azure Databricks workspaces and the associated cloud infrastructure using a flexible, powerful tool. The goal of the Databricks Terraform provider is to support all Azure Databricks REST APIs, supporting automation of the most complicated aspects of deploying and managing your data platforms. The Databricks Terraform Provider is the recommended tool for reliably deploying and managing clusters and jobs, provisioning Azure Databricks workspaces, and configuring data access.

### Standardize compute configurations

Standardizing computing environments ensures that the same software, libraries, and configurations are used across all environments. This consistency makes it easier to reproduce results, debug problems, and maintain systems across environments. With standardized environments, teams can save time and resources by eliminating the need to configure and set up environments from scratch. This also reduces the risk of errors and inconsistencies that can occur during manual setup. Standardization also enables the implementation of consistent security policies and practices across all environments. This can help organizations better manage risk and comply with regulatory requirements. Finally, standardization can help organizations better manage costs by reducing waste and optimizing resource utilization.

Standardization covers both environment setup and ongoing resource management. For consistent setup, Databricks recommends using [infrastructure as code](#iac). To ensure that compute resources launched over time are configured consistently, use [compute policies](<../../25_Administration/policies/_index.md>). Databricks workspace administrators can limit a user's or group's compute creation privileges based on a set of policy rules. They can enforce Spark configuration settings and enforce cluster-scoped library installations. You can also use compute policies to define T-shirt size clusters (S, M, L) for projects as a standard work environment.

### Use Unity Catalog managed tables

Tables in Unity Catalog can be created as [managed tables](<../../21_Tables/managed/_index.md>) or [external tables](<../../21_Tables/external.md>). To create external tables you must specify the object storage location, and you are responsible for maintaining and optimizing these tables. For managed tables, Databricks manages the entire data lifecycle, the storage location and file layout, and enables [predictive optimization](<../../21_Tables/predictive_optimization/_index.md>). This eliminates the need for manual maintenance or setting up maintenance jobs and ensures that tables are automatically optimized for performance based on the actual query patterns.

It is recommended to use [Unity Catalog managed tables](<../../21_Tables/managed/_index.md>) for all tabular data managed in Databricks.

### Use automated workflows for jobs

Setting up automated workflows for jobs can help reduce unnecessary manual tasks and improve productivity through the DevOps process of creating and deploying jobs. The Data + AI Platform provides two ways to do this:

- **Lakeflow Jobs:**

  [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>) orchestrates data processing, machine learning, and analytics pipelines on the Databricks Data + AI Platform. It is a fully managed orchestration service integrated with the Databricks platform:

  - [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>) are a way to run your data processing and analytics applications in a Databricks workspace. Your job can be a single task or have many tasks with complex dependencies. Databricks manages the task orchestration, cluster management, monitoring, and error reporting for all of your jobs.
  - [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) extend Apache Spark™ Declarative Pipelines (SDP), a declarative framework for building reliable, maintainable, and testable data processing pipelines. You define the transformations you want to perform on your data, and Lakeflow pipelines manage task orchestration, cluster management, monitoring, data quality, and error handling.

- **External orchestrators:**

  The comprehensive Azure Databricks REST API is used by external orchestrators to orchestrate Databricks assets, notebooks, and jobs. See:

  - [Apache Airflow](https://airflow.apache.org/docs/apache-airflow-providers-databricks/stable/index.html).
  - [Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/solution-template-databricks-notebook).

We recommend using Lakeflow Jobs for all task dependencies in Databricks and - if needed - integrating these encapsulated workflows into the external orchestrator

### Use automated and event-driven file ingestion

Event-driven (vs. schedule-driven) file ingestion has several benefits, including efficiency, increased data freshness, and real-time data ingestion. Running a job only when an event occurs ensures that you don't waste resources, which saves money.

[Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) incrementally and efficiently processes new data files as they arrive in cloud storage. It can ingest many file formats like JSON, CSV, PARQUET, AVRO, ORC, TEXT, and BINARYFILE. With an input folder on the cloud storage, Auto Loader automatically processes new files as they arrive.

For one-off ingestions, consider using the command [`COPY INTO`](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/copy-into/) instead.

### Use ETL frameworks for data pipelines

While it is possible to perform ETL tasks manually, there are many benefits to using a framework.
A framework brings consistency and repeatability to the ETL process. By providing pre-built functions and tools, a framework can automate common tasks, saving time and resources. ETL frameworks can handle large volumes of data and can be easily scaled up or down as needed. This makes it easier to manage resources and respond to changing business needs. Many frameworks include built-in error handling and logging capabilities, making it easier to identify and resolve problems. And they often include data quality checks and validations to ensure that data meets certain standards before it is loaded into the data warehouse or data lake.

Lakeflow pipelines extend Apache Spark™ Declarative Pipelines (SDP), a declarative framework for building reliable, maintainable, and testable data processing pipelines. You define the transformations you want to perform on your data, and Lakeflow pipelines handle task orchestration, cluster management, monitoring, data quality, and error handling.

With Lakeflow pipelines, you can define end-to-end data pipelines in SQL or Python: Specify the data source, transformation logic, and target state of the data. Lakeflow pipelines maintain dependencies and automatically determine the infrastructure on which to run the job.

To manage data quality, Lakeflow pipelines monitor data quality trends over time and prevent bad data from entering tables through validation and integrity checks with predefined error policies. See [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>).

### Follow the deploy-code approach for ML workloads

Code and models often progress asynchronously through the software development stages. There are two ways to achieve this:

- *deploy code*: An ML project is coded in the development environment, and this code is then moved to the staging environment, where it is tested. Following successful testing, the project code is deployed to the production environment, where it is executed.
- *deploy model*: Model training is executed in the development environment. The produced model artifact is then moved to the staging environment for model validation checks, before deployment of the model to the production environment.

See [Model deployment patterns](<../../15_Machine_learning/deployment_patterns.md>).

Databricks recommends a deploy-code approach for the majority of use cases. The main advantages of this model are:

- This fits traditional software engineering workflows, using familiar tools like Git and CI/CD systems.
- It supports automated retraining in a locked-down environment.
- It requires only the production environment to have read access to prod training data.
- It provides full control over the training environment, helping to simplify reproducibility.
- It enables the data science team to use modular code and iterative testing, helping with coordination and development in larger projects.

This is described in detail in the Databricks ebook [The Big Book of MLOps](https://www.databricks.com/p/ebook/the-big-book-of-mlops).

### Use a model registry to decouple code and model lifecycle

Since model lifecycles do not correspond one-to-one to code lifecycles, Unity Catalog allows the full lifecycle of ML models to be managed in its hosted version of the MLflow Model Registry. [Models in Unity Catalog](<../../15_Machine_learning/manage_model_lifecycle/_index.md>) extends the benefits of Unity Catalog to ML models, including centralized access control, auditing, lineage, and model discovery across workspaces. Models in Unity Catalog are compatible with the open source MLflow Python client.

### Automate ML experiment tracking

Tracking ML experiments is the process of saving relevant metadata for each experiment and organizing the experiments. This metadata includes experiment inputs/outputs, parameters, models, and other artifacts. The goal of experiment tracking is to create reproducible results across every stage of the ML model development process. Automating this process makes scaling the number of experiments easier, and ensures consistency in the metadata captured across all experiments.

[Databricks Autologging](<../../15_Machine_learning/databricks_autologging/_index.md>) is a no-code solution that extends MLflow automatic logging to deliver automatic experiment tracking for machine learning training sessions on Azure Databricks. Databricks Autologging automatically captures model parameters, metrics, files, and lineage information when you train models with training runs recorded as MLflow tracking runs.

### Reuse the same infrastructure to manage ML pipelines

The data used for ML pipelines typically comes from the same sources as the data used for other data pipelines. ML and data pipelines are similar in that they both prepare data for business user analysis or model training. Both also need to be scalable, secure, and properly monitored. In both cases, the infrastructure used should support these activities.

Use [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) to automate deployments of ML environments. ML requires deploying infrastructure such as inference jobs, serving endpoints, and featurization jobs. All ML pipelines can be automated as [jobs](<../../07_Data_Engineering/jobs.md>), and many data-centric ML pipelines can use the more specialized [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) to ingest images and other data and [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) to compute features or to monitor metrics.

Ensure to use [Model Serving](<../../15_Machine_learning/model_serving/_index.md>) for enterprise-grade deployment of ML models.

### Utilize declarative management for complex data and ML projects

Declarative frameworks within MLOps allow teams to define desired outcomes in high-level terms and let the system handle the details of execution, simplifying the deployment and scaling of ML models. These frameworks support continuous integration and deployment, automate testing and infrastructure management, and ensure model governance and compliance, ultimately accelerating time to market and increasing productivity across the ML lifecycle.

[Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>) are a tool for streamlining the development of complex data, analytics, and ML projects for the Databricks platform. Bundles make it easy to manage complex projects during active development by providing CI/CD capabilities in your software development workflow using a single, concise, and declarative YAML syntax. By using bundles to automate your project's testing, deployment, and configuration management, you can reduce errors while promoting software best practices across your organization as templated projects.
