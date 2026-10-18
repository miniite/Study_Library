---
id: "TOOLS/Databricks/MS_Learn/23_Developers/overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/languages/overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Choose a development language

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/languages/overview)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the primary languages that Databricks supports, and how to make the best choice for your scenarios.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/languages/overview](https://learn.microsoft.com/en-us/azure/databricks/languages/overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks supports the use of different programming languages for development and data engineering. This article outlines the available options, where those languages can be used, and their limitations.

## Recommendations

Databricks recommends Python and SQL for new projects:

- **Python** is a very popular general-purpose programming language. PySpark DataFrames make it easy to create testable, modular transformations. The Python ecosystem also supports a wide range of libraries supports a wide range of libraries for extending your solution.
- **SQL** is a very popular language for managing and manipulating relational datasets by performing operations like querying, updating, inserting, and deleting data. SQL is a good choice if your background is primarily in databases or data warehousing. SQL can also be embedded in Python using `spark.sql`.

The following languages have limited support, so Databricks does not recommend them for new data engineering projects:

- **Scala** is the language that is used for the development of Apache Spark™.
- **R** is only fully supported in Databricks notebooks.

Language support also varies depending on the feature capabilities used to build data pipelines and other solutions. For example, Lakeflow pipelines support Python and SQL, whereas workflows allows you to create data pipelines using Python, SQL, Scala, and Java.

Note

Other languages can be used to interact with Databricks to query data or perform data transformations. However, these interactions are primarily in the context of integrations with external systems. In these cases, a developer can use almost any programming language to interact with Databricks through the [Databricks REST API](https://docs.databricks.com/api/workspace/introduction), [ODBC/JDBC drivers](<../24_Technology_partners/jdbc_odbc_bi.md>), specific languages with [Databricks SQL connector](<sql_drivers_tools.md>) support (Go, Python, Javascript/Node.js), or languages that have [Spark Connect](https://spark.apache.org/spark-connect/) implementations, such as Go and Rust.

## Workspace development vs local development

You can develop data projects and pipelines using the Databricks workspace or an IDE (integrated development environment) on your local machine, but starting new projects in the Databricks workspace is recommended. The workspace is accessible using a web browser, it provides easy access to data in Unity Catalog, and it supports powerful debugging capabilities and features such as the Genie Code.

Develop code in the Databricks workspace using Databricks notebooks or the SQL editor. Databricks notebooks support multiple programming languages even inside the same notebook, so you can develop using Python, SQL, and Scala.

There are several advantages of developing code directly in the Databricks workspace:

- The feedback loop is faster. You can immediately test written code on real data.
- The built-in, context-aware Genie Code can speed up the development and help fix problems.
- You can easily schedule notebooks and queries directly from the Databricks workspace.
- For Python development, you can correctly structure your Python code by using files as Python packages in a workspace.

However, local development within an IDE provides the following advantages:

- IDEs have better tools for working with software projects, such as navigation, code refactoring, and static code analysis.
- You can choose how you control your source, and if you use Git, more advanced functionality is available locally than in the workspace with Git folders.
- There is a wider range of supported languages. For example, you can develop code using Java and deploy it as a JAR task.
- There is better support for code debugging.
- There is better support for working with unit tests.

## Language selection example

Language selection for data engineering is visualized using the following decision tree:

![Data engineering language decision tree](<../_media/data_eng_decision_851b0c_0be5c1.png>)

## Developing Python code

The Python language has first-class support on Databricks. You can use it in Databricks notebooks, Lakeflow pipelines and workflows, to develop [UDFs](<udf/_index.md>), and also deploy it as a Python script and as wheels.

When developing Python projects in the Databricks workspace, whether as notebooks or in files, Databricks provides tools such as code completion, navigation, syntax validation, code generation using Genie Code, interactive debugging, and [more](<../20_Notebooks/notebook_editor/_index.md>). Developed code can be executed interactively, deployed as a Databricks workflow or Lakeflow pipelines, or even as a function in Unity Catalog. You can structure your code by splitting it into [separate Python packages](<../06_Data_guides/workspace_modules.md>) that can then be used in multiple pipelines or jobs.

Databricks provides an [extension for Visual Studio Code](<vscode_ext.md>) and JetBrains offers a [plugin for PyCharm](https://www.jetbrains.com/help/pycharm/databricks.html) that allow you to develop Python code in an IDE, synchronize code to a Databricks workspace, execute it inside the workspace, and perform step-by-step debugging using [Databricks Connect](<databricks_connect_fba110.md>). The developed code can then be deployed using [Declarative Automation Bundles](<bundles_ac2b9f.md>) as a Databricks job or pipeline.

## Developing SQL code

The SQL language can be used inside Databricks notebooks or as Databricks queries using the SQL editor. In both cases, a developer gets access to tools such as code completion, and the context-aware Genie Code that can be used for code generation and fixing problems. The developed code can be deployed as a job or pipeline.

Databricks workflows also allow you to execute SQL code stored in a file. You can use an IDE to create these files and upload them to the workspace. Another popular use of SQL is in data engineering pipelines developed using [dbt (data build tool)](<../24_Technology_partners/dbt.md>). Databricks workflows supports orchestrating dbt projects.

## Developing Scala code

Scala is the original language of Apache Spark™. It's a powerful language, but it has a steep learning curve. Although Scala is a [supported language in Databricks notebooks](<scala.md>), there are some limitations related to how Scala classes and objects are created and maintained that may make development of complex pipelines more difficult. Typically IDEs provide better support for the development of Scala code, which can then be deployed using JAR tasks in Databricks workflows.

## Additional resources

- [Develop on Databricks](<developers/_index.md>) is an entry point for documentation about different development options for Databricks.
- The [developer tools](<dev_tools.md>) page describes different development tools that can be used to develop locally for Databricks, including [Declarative Automation Bundles](<bundles_ac2b9f.md>) and plugins for IDEs.
- [Develop code in Databricks notebooks](<../20_Notebooks/notebooks_code/_index.md>) describes how to develop in the Databricks workspace using Databricks notebooks.
- [Write queries and explore data in the SQL editor](<../09_Data_warehousing/sql_editor.md>). This article describes how to use the Databricks SQL editor to work with SQL code.
- [Develop Lakeflow pipelines](<../07_Data_Engineering/pipelines.md>) describes the development process for Lakeflow pipelines.
- [Databricks Connect](<databricks_connect_fba110.md>) allows you to connect to Databricks clusters and execute code from your local environment.
- Learn how to use [Genie Code](<../11_Genie/features_capabilities.md>) for faster development and to resolve code issues.
