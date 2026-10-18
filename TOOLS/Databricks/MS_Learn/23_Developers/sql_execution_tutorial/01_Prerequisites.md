---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sql_execution_tutorial/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Statement Execution API: Run SQL on warehouses - Prerequisites

[← overview](<_index.md>) · [Step 1: Execute a SQL statement and save the data result as JSON →](<02_Step_1_Execute_a_SQL_statement_and.md>) · section 1/6 of [Statement Execution API: Run SQL on warehouses](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to use the SQL Statement Execution API in Databricks SQL with this hands-on tutorial.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/sql-execution-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you start this tutorial, be sure that you have:

- Either Databricks CLI version 0.205 or above or `curl`, as follows:

  - The Databricks CLI is a command-line tool for sending and receiving Databricks REST API requests and responses. If you use Databricks CLI version 0.205 or above, it must be configured for authenticating with your Azure Databricks workspace. See [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) and [Authentication for the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication).

    For example, to authenticate with Databricks personal access token authentication, follow the steps at [Create personal access tokens for workspace users](<../pat/_index.md>).

    And then to use the Databricks CLI to create an Azure Databricks configuration profile for your personal access token, do the following:

    Note

    The following procedure uses the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) to create an Azure Databricks [configuration profile](<../config_profiles.md>) with the name `DEFAULT`. If you already have a `DEFAULT` configuration profile, this procedure overwrites your existing `DEFAULT` configuration profile.

    To check whether you already have a `DEFAULT` configuration profile, and to view this profile's settings if it exists, use the Databricks CLI to run the command `databricks auth env --profile DEFAULT`.

    To create a configuration profile with a name other than `DEFAULT`, replace the `DEFAULT` part of `--profile DEFAULT` in the following `databricks configure` command with a different name for the configuration profile.

    1. Use the [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install) to create an Azure Databricks [configuration profile](<../config_profiles.md>) named `DEFAULT` that uses Azure Databricks personal access token authentication. To do this, run the following command:

       ```bash
       databricks configure --profile DEFAULT
       ```
    2. For the prompt **Databricks Host**, enter your Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.
    3. For the prompt **Personal Access Token**, enter the Azure Databricks personal access token for your workspace.

    In this tutorial's Databricks CLI examples, note the following:

    - This tutorial assumes that you have an environment variable `DATABRICKS_SQL_WAREHOUSE_ID` on your local development machine. This environment variable represents the ID of your Databricks SQL warehouse. This ID is the string of letters and numbers following `/sql/1.0/warehouses/` in the **HTTP path** field for your warehouse. To learn how to get your warehouse's **HTTP path** value, see [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
    - If you use the Windows Command shell instead of a command shell for Unix, Linux, or macOS, replace `\` with `^`, and replace `${...}` with `%...%`.
    - If you use the Windows Command shell instead of a command shell for Unix, Linux, or macOS, in JSON document declarations, replace the opening and closing `'` with `"`, and replace inner `"` with `\"`.
  - [curl](https://curl.se/) is a command-line tool for sending and receiving REST API requests and responses. See also [Install curl](https://everything.curl.dev/install). Or, adapt this tutorial's `curl` examples for use with similar tools such as [HTTPie](https://httpie.io/cli).

    In this tutorial's `curl` examples, note the following:

    - Instead of `--header "Authorization: Bearer ${DATABRICKS_TOKEN}"`, you can use a [.netrc](https://docs.databricks.com/api/workspace/tokenmanagement) file. If you use a `.netrc` file, replace `--header "Authorization: Bearer ${DATABRICKS_TOKEN}"` with `--netrc`.
    - If you use the Windows Command shell instead of a command shell for Unix, Linux, or macOS, replace `\` with `^`, and replace `${...}` with `%...%`.
    - If you use the Windows Command shell instead of a command shell for Unix, Linux, or macOS, in JSON document declarations, replace the opening and closing `'` with `"`, and replace inner `"` with `\"`.

    Also, for this tutorial's `curl` examples, this tutorial assumes you have the following environment variables on your local development machine:

    - `DATABRICKS_HOST`, representing the [workspace instance name](<../../05_Workspace_UI/workspace_details.md#workspace-url>), for example `adb-1234567890123456.7.azuredatabricks.net`, for your Azure Databricks workspace.
    - `DATABRICKS_TOKEN`, representing an Azure Databricks [personal access token](<../pat/_index.md>) for your Azure Databricks workspace user.
    - `DATABRICKS_SQL_WAREHOUSE_ID`, representing the ID of your Databricks SQL warehouse. This ID is the string of letters and numbers following `/sql/1.0/warehouses/` in the **HTTP path** field for your warehouse. To learn how to get your warehouse's **HTTP path** value, see [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).

    Note

    As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../../25_Administration/manage_service_principals/_index.md>).

    To create an Azure Databricks personal access token, follow the staps in [Create personal access tokens for workspace users](<../pat/_index.md>).

    Warning

    Databricks strongly discourages hard-coding information into your scripts, as this sensitive information can be exposed in plain text through version control systems. Databricks recommends that you use approaches such as environment variables that you set on your development machine instead. Removing such hard-coded information from your scripts helps to make those scripts more portable as well.
- This tutorial assumes that you also have [jq](https://stedolan.github.io/jq/), a command-line processor for querying JSON response payloads, which the Databricks SQL Statement Execution API returns to you after each call that you make to the Databricks SQL Statement Execution API. See [Download jq](https://stedolan.github.io/jq/download/).
- You must have at least one table that you can execute SQL statements against. This tutorial is based on the `lineitem` table in the `tpch` schema (also known as a database) within the `samples` catalog. If you do not have access to this catalog, schema, or table from your workspace, substitute them throughout this tutorial with your own.
