---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/dbt"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to dbt Core

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn what is dbt, and how to connect your Azure Databricks workspace to dbt Core, an open-source command line tool that enables data teams to transform data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt](https://learn.microsoft.com/en-us/azure/databricks/partners/prep/dbt); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains what dbt is, how to install dbt Core, and how to connect. The hosted version of dbt, called dbt Cloud is also available. For more information, see [Connect to dbt Cloud](<dbt_cloud/_index.md>).

## What is dbt?

dbt (data build tool) is a development environment for transforming data by writing select statements. dbt turns these select statements into tables and views. dbt compiles your code into raw SQL and then runs that code on the specified database in Azure Databricks. dbt supports collaborative coding patterns and best practices, including version control, documentation, and modularity.

dbt does not extract or load data. dbt focuses on the transformation step only, using a “transform after load” architecture. dbt assumes that you already have a copy of your data in your database.

dbt Core enables you to write dbt code in the IDE of your choice on your local development machine and then run dbt from the command line. dbt Core includes the dbt Command Line Interface (CLI). The [dbt CLI](https://docs.getdbt.com/dbt-cli/cli-overview) is free to use and [open source](https://github.com/dbt-labs/dbt).

dbt Core (and dbt Cloud) can use hosted git repositories. For more information, see [Creating a dbt project](https://docs.getdbt.com/docs/building-a-dbt-project/projects#creating-a-dbt-project) and [Using an existing project](https://docs.getdbt.com/docs/building-a-dbt-project/projects#using-an-existing-project) on the dbt website.

## Installation requirements

Before you install dbt Core, you must install the following on your local development machine:

- [Python](https://www.python.org/downloads/) 3.7 or higher
- A utility for creating Python virtual environments (such as [pipenv](https://docs.python-guide.org/dev/virtualenvs/))

You also need one of the following to authenticate:

- (Recommended) dbt Core enabled as an OAuth application in your account. This is enabled by default.
- A personal access token

  Note

  As a security best practice when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use OAuth tokens.

  If you use personal access token authentication, Databricks recommends using personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

## Step 1: Install the dbt Databricks adapter

We recommend using a *[Python virtual environment](https://realpython.com/python-virtual-environments-a-primer/)* because it isolates package versions and code dependencies to that specific environment, regardless of the package versions and code dependencies in other environments. This helps reduce unexpected package version mismatches and code dependency collisions.

Databricks recommends version 1.8.0 or greater of the [dbt-databricks package](https://pypi.org/project/dbt-databricks/#history).

Important

If your local development machine uses any of the following operating systems, you must complete additional steps first: CentOS, MacOS, Ubuntu, Debian, and Windows. See the “Does my operating system have prerequisites” section of [Use pip to install dbt](https://docs.getdbt.com/dbt-cli/install/pip) on the dbt Labs website.

## Step 2: Create a dbt project and specify and test connection settings

Create a dbt *project* (a collection of related directories and files required to use dbt). You then configure your connection *profiles*, which contain connection settings to an Azure Databricks [compute](<../18_Compute/configure/_index.md>), a [SQL warehouse](<../18_Compute/sql_warehouse.md>), or both. To increase security, dbt projects and profiles are stored in separate locations by default.

1. With the virtual environment still activated, run the [dbt init](https://docs.getdbt.com/reference/commands/init) command with the project name. This example procedure creates a project named `my_dbt_demo`.

   ```bash
   dbt init my_dbt_demo
   ```
2. When you are prompted to choose a `databricks` or `spark` database, enter the number that corresponds to `databricks`.
3. When prompted for a `host` value, do the following:

   - For a compute, enter the **Server Hostname** value from the [Advanced Options, JDBC/ODBC](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) tab for your Azure Databricks compute.
   - For a SQL warehouse, enter the **Server Hostname** value from the [Connection Details](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) tab for your SQL warehouse.
4. When prompted for an `http_path` value, do the following:

   - For a compute, enter the **HTTP Path** value from the [Advanced Options, JDBC/ODBC](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) tab for your Azure Databricks compute.
   - For a SQL warehouse, enter the **HTTP Path** value from the [Connection Details](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details) tab for your SQL warehouse.
5. To choose an authentication type, enter the number that corresponds with `use oauth` (recommended) or `use access token`.
6. If you chose `use access token` for your authentication type, enter the value of your Azure Databricks [personal access token](<../23_Developers/pat/_index.md>).

   Note

   As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).
7. When prompted for the `desired Unity Catalog option` value, enter the number that corresponds with `use Unity Catalog` or `not use Unity Catalog`.
8. If you chose to use Unity Catalog, enter the desired value for `catalog` when prompted. This is the initial catalog where dbt builds your models.
9. Enter the desired values for `schema` and `threads` when prompted. The `threads` value sets how many models dbt builds in parallel. Start with `4` and adjust based on your compute or SQL warehouse capacity and any database concurrency limits. For more information, see [Using threads](https://docs.getdbt.com/docs/running-a-dbt-project/using-threads) in the dbt documentation.
10. dbt writes your entries to a `profiles.yml` file. The location of this file is listed in the output of the `dbt init` command. You can also list this location later by running the `dbt debug --config-dir` command. You can open this file now to examine and verify its contents.

    If you chose `use oauth` for your authentication type, add your machine-to-machine (M2M) or user-to-machine (U2M) authentication profile to `profiles.yml`.

    For examples, see [Configure Azure Databricks sign-on from dbt Core with Microsoft Entra ID](<configure_oauth_dbt.md>).

    Databricks does not recommend specifying secrets in `profiles.yml` directly. Instead, set the client ID and client secret as environment variables.
11. Confirm the connection details by running the `dbt debug` command on the `my_dbt_demo` directory.

    If you chose `use oauth` for your authentication type, you're prompted to sign in with your identity provider.

    Important

    Before you begin, verify that your compute or SQL warehouse is running.

    You should see output similar to the following:

    ```bash
    cd my_dbt_demo
    dbt debug
    ```

    ```console
    ...
    Configuration:
      profiles.yml file [OK found and valid]
      dbt_project.yml file [OK found and valid]

    Required dependencies:
      - git [OK found]

    Connection:
      ...
      Connection test: OK connection ok
    ```

## Next steps

- Create, run, and test dbt Core models locally. See the [dbt Core tutorial](<dbt_core_tutorial/_index.md>).
- Run dbt Core projects as Azure Databricks job tasks. See [Use dbt transformations in Lakeflow Jobs](<../07_Data_Engineering/use_dbt_in_workflows/_index.md>).

## Additional resources

- [What, exactly, is dbt?](https://www.getdbt.com/blog/what-exactly-is-dbt)
- [Analytics Engineering for Everyone: Databricks in dbt Cloud](https://blog.getdbt.com/analytics-engineering-for-everyone-databricks-in-dbt-cloud/) on the dbt website.
- [dbt Getting Started tutorial](https://docs.getdbt.com/tutorial/setting-up)
- [dbt documentation](https://docs.getdbt.com/docs)
- [dbt CLI documentation](https://docs.getdbt.com/dbt-cli/cli-overview)
- [dbt + Databricks Demo](https://github.com/dbt-labs/dbt-databricks-demo)
- [dbt blog](https://blog.getdbt.com/)
