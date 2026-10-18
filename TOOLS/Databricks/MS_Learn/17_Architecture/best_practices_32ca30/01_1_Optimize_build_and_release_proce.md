---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_32ca30/01_1_Optimize_build_and_release_proce"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for operational excellence - 1. Optimize build and release processes

[← overview](<_index.md>) · [2. Automate deployments and workloads →](<02_2_Automate_deployments_and_workloa.md>) · section 1/4 of [Best practices for operational excellence](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Best practices for operational excellence on Azure Databricks: automate build and release, standardize workspaces, manage capacity, and monitor operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Create a dedicated Databricks operations team

A common best practice is to have a platform operations team to enable data teams to work on one or more data platforms. This team is responsible for creating blueprints and best practices internally. They provide tools - for example, for infrastructure automation and self-service access - and ensure that security and compliance requirements are met. This puts the burden of securing platform data on a central team, allowing distributed teams to focus on working with data and generating new insights.

### Use Enterprise source code management (SCM)

Source code management (SCM) helps developers work more effectively, which can lead to faster release velocity and lower development costs. Having a tool that helps track changes, maintain code integrity, detect bugs, and roll back to previous versions is an important component of your overall solution architecture.

[Databricks Git folders](<../../23_Developers/repos.md>) allow users to store notebooks or other files in a Git repository, providing features like cloning a repository, committing and pushing, pulling, branch management and viewing file diffs. Use Git folders for better code visibility and tracking.

### Standardize DevOps processes (CI/CD)

Continuous integration and continuous delivery (CI/CD) refers to developing and deploying software in short, frequent cycles using automated pipelines. While this is not a new process, having been ubiquitous in traditional software engineering for decades, it is becoming an increasingly necessary process for data engineering and data science teams. For data products to be valuable, they must be delivered in a timely manner. In addition, consumers must have confidence in the validity of the results within these products. By automating the process of building, testing, and deploying code, development teams can deliver releases more frequently and reliably than the manual processes that still dominate many data engineering and data science teams. See [CI/CD on Azure Databricks](<../../23_Developers/ci_cd_c51792/_index.md>).

For more information on best practices for code development using Databricks, see [Developer best practices on Databricks](<../../23_Developers/best_practices/_index.md>). Together with the Declarative Automation Bundles, you can create automated deployment processes using GitHub actions, Azure DevOps pipelines, or Jenkins jobs.

### Standardize MLOps processes

MLOps processes provide reproducibility of ML pipelines, enabling more tightly-coupled collaboration across data teams, reducing conflict with devops and IT, and accelerating release velocity. As many models are used to drive key business decisions, standardizing MLops processes ensures that models are developed, tested, and deployed consistently and reliably.

Building and deploying ML models is complex. There are many options available to achieve this, but little in the way of well-defined standards. As a result, over the past few years, we have seen the emergence of machine learning operations (MLOps). MLOps is a set of processes and automation for managing models, data, and code to improve performance stability and long-term efficiency in ML systems. It covers data preparation, exploratory data analysis (EDA), feature engineering, model training, model validation, deployment, and monitoring.

[MLOps on the Databricks platform](<../../15_Machine_learning/mlops_workflow/_index.md>) can help you optimize the performance and long-term efficiency of your machine learning (ML) system:

- **Always keep your business goals in mind:** Just as the core purpose of ML in a business is to enable data-driven decisions and products, the core purpose of MLOps is to ensure that those data-driven applications remain stable, are kept up to date and continue to have positive impacts on the business. When prioritizing technical work on MLOps, consider the business impact: Does it enable new business use cases? Does it improve data teams' productivity? Does it reduce operational costs or risks?
- **Manage AI applications and ML models with a specialized but open tool:** You can use MLflow (the largest open source AI engineering platform for agents, LLMs, and ML models) to debug, evaluate, monitor, and optimize your AI applications while controlling costs and managing access to models and data. See [MLflow on Databricks](<../../15_Machine_learning/mlflow/_index.md>).
- **Implement MLOps in a modular fashion:** As with any software application, code quality is paramount for an ML application. Modularized code enables testing of individual components and mitigates difficulties with future code refactoring. Define clear steps (like training, evaluation, or deployment), super steps (like training-to-deployment pipeline), and responsibilities to clarify the modular structure of your ML application.

This is described in detail in the Databricks ebook [The Big Book of MLOps](https://www.databricks.com/p/ebook/the-big-book-of-mlops).

### Define environment isolation strategy

When an organization uses a data platform like Databricks, there is often a need to have data isolation boundaries between environments (such as development and production) or between organizational operating units.

Isolation standards may vary for your organization, but typically they include the following expectations:

- Users can only gain access to data based on specified access rules.
- Data can be managed only by designated people or teams.
- Data is physically separated in storage.
- Data can be accessed only in designated environments.

In Databricks, the workspace is the primary data processing environment and there are several scenarios where separate workspaces improve the overall setup, for example:

- Isolate different business units with their own workspaces to avoid sharing the workspace administrator and to ensure that no assets in Databricks are shared unintentionally between business units.
- Isolate software development lifecycle environments (such as development, staging, and production). For example, a separate production workspace allows you to test new workspace settings before applying them to production. Or the production environment might require more stringent workspace settings than the development environment. If you must deploy development, staging, and production environments on different virtual networks, you also need different workspaces for the three environments.
- Split workspaces to overcome resource limitations: Cloud accounts/subscriptions have resource limitations. Splitting workspaces into different subscriptions/accounts is one way to ensure that enough resources are available for each workspace. In addition, Databricks workspaces also have [resource limitations](https://learn.microsoft.com/en-us/azure/databricks/resources/limits). Splitting workspaces ensures that workloads in each workspace always have access to the full set of resources.

However, there are some drawbacks to shared workspaces that should be considered as well:

- Notebook collaboration does not work across workspaces.

- For multiple workspaces, both setup and maintenance must be fully automated (by Terraform, ARM, REST API, or other means). This is especially important for migration purposes.
- If each workspace needs to be secured at the network layer (for example, to protect against data exfiltration), the required network infrastructure can be very expensive, especially for large numbers of workspaces.

It is important to find a balance between the need for isolation and the need for collaboration and the effort required to maintain it.

### Define catalog strategy for your enterprise

Along with an environmental isolation strategy, organizations need a strategy for structuring and separating metadata and data. Data, including personally identifiable information, payment, or health information, carries a high potential risk, and with the ever-increasing threat of data breaches, it is important to separate and protect sensitive data no matter what organizational strategy you choose. Separate your sensitive data from non-sensitive data, both logically and physically.

An organization can require that certain types of data be stored in specific accounts or buckets in its cloud tenant. The Unity Catalog metastore allows metadata to be structured by its three-level `catalog > schema > tables/views/volumes` namespace, with storage locations configured at the metastore, catalog, or schema level to meet such requirements.

Organizational and compliance requirements often dictate that you keep certain data only in certain environments. You may also want to keep production data isolated from development environments, or ensure that certain data sets and domains are never merged. In Databricks, the workspace is the primary computing environment and catalogs are the primary data domain. Using the Unity Catalog metastore, administrators and catalog owners can bind catalogs to specific workspaces. These environment-aware bindings help you to ensure that only certain catalogs are available within a workspace, regardless of the specific data object permissions granted to a user.

For a full discussion of these topics, see [Unity Catalog best practices](<../../27_Unity_Catalog/best_practices_4be761/_index.md>)
