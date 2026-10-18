---
id: "TOOLS/Databricks/MS_Learn/23_Developers/databricks_sql_cli/03_Authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-sql-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks SQL CLI - Authentication

[← Install the Databricks SQL CLI](<02_Install_the_Databricks_SQL_CLI.md>) · [Query sources →](<04_Query_sources.md>) · section 3/4 of [Databricks SQL CLI](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Demonstrates how to use the Databricks SQL command line interface (Databricks SQL CLI) to run SQL queries on Databricks SQL warehouses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-sql-cli](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-sql-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To authenticate, you must provide the Databricks SQL CLI with your warehouse's [connection details](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details). Specifically, you need the **Server hostname** and **HTTP path** values. You must also product the Databricks SQL CLI with the proper authentication credentials.

The Databricks SQL CLI supports Databricks personal access tokens (PATs). To use Azure Databricks PAT authentication, you must create a personal access token. For details on this process, see [Authenticate with Azure Databricks personal access tokens (legacy)](<../pat/_index.md>).

Microsoft Entra ID tokens are not supported.

You can provide this authentication information to the Databricks SQL CLI in several ways:

- In the `dbsqlclirc` settings file in its default location (or by specifying an alternate settings file through the `--clirc` option each time you run a command with the Databricks SQL CLI). See [Settings file](#settings-file).
- By setting the `DBSQLCLI_HOST_NAME`, `DBSQLCLI_HTTP_PATH` and `DBSQLCLI_ACCESS_TOKEN` environment variables. See [Environment variables](#environment-variables).
- By specifying the `--hostname`, `--http-path`, and `--access-token` options each time you run a command with the Databricks SQL CLI. See [Command options](#command-options).

Note

The `dbsqlclirc` settings file must be present, even if you set the preceding environment variables or specify the preceding command options or both.

Whenever you run the Databricks SQL CLI, it looks for authentication details in the following order and stops when it finds the first set of details:

1. The `--hostname`, `--http-path`, and `--access-token` options.
2. The `DBSQLCLI_HOST_NAME`, `DBSQLCLI_HTTP_PATH` and `DBSQLCLI_ACCESS_TOKEN` environment variables.
3. The `dbsqlclirc` settings file in its default location (or an alternate settings file specified by the `--clirc` option).

### Settings file

To use the `dbsqlclirc` settings file to provide the Databricks SQL CLI with authentication details for your Databricks SQL warehouse, run the Databricks SQL CLI for the first time, as follows:

```bash
dbsqlcli
```

The Databricks SQL CLI creates a settings file for you, at `~/.dbsqlcli/dbsqlclirc` on Unix, Linux, and macOS, and at `%HOMEDRIVE%%HOMEPATH%\.dbsqlcli\dbsqlclirc` or `%USERPROFILE%\.dbsqlcli\dbsqlclirc` on Windows. To customize this file:

1. Use a text editor to open and edit the `dbsqlclirc` file.
2. Scroll to the following section:

   ```
   # [credentials]
   # host_name = ""
   # http_path = ""
   # access_token = ""
   ```
3. Remove the four `#` characters, and:

   1. Next to `host_name`, enter your warehouse's **Server hostname** value from the requirements between the `""` characters.
   2. Next to `http_path`, enter your warehouse's **HTTP path** value from the requirements between the `""` characters.
   3. Next to `access_token`, enter your personal access token value from the requirements between the `""` characters.

   For example:

   ```
   [credentials]
   host_name = "adb-12345678901234567.8.azuredatabricks.net"
   http_path = "/sql/1.0/warehouses/1abc2d3456e7f890a"
   access_token = "dapi12345678901234567890123456789012"
   ```
4. Save the `dbsqlclirc` file.

Alternatively, instead of using the `dbsqlclirc` file in its default location, you can specify a file in a different location by adding the `--clirc` command option and the path to the alternate file. That alternate file's contents must conform to the preceding syntax.

### Environment variables

To use the `DBSQLCLI_HOST_NAME`, `DBSQLCLI_HTTP_PATH`, and `DBSQLCLI_ACCESS_TOKEN` environment variables to provide the Databricks SQL CLI with authentication details for your Databricks SQL warehouse, do the following:

#### Unix, Linux, and macOS

To set the environment variables for only the current terminal session, run the following commands. To set the environment variables for all terminal sessions, enter the following commands into your shell's startup file and then restart your terminal. In the following commands, replace the value of:

- `DBSQLCLI_HOST_NAME` with your warehouse's **Server hostname** value from the requirements.
- `DBSQLCLI_HTTP_PATH` with your warehouse's **HTTP path** value from the requirements.
- `DBSQLCLI_ACCESS_TOKEN` with your personal access token value from the requirements.

```bash
export DBSQLCLI_HOST_NAME="adb-12345678901234567.8.azuredatabricks.net"
export DBSQLCLI_HTTP_PATH="/sql/1.0/warehouses/1abc2d3456e7f890a"
export DBSQLCLI_ACCESS_TOKEN="dapi12345678901234567890123456789012"
```

#### Windows

To set the environment variables for only the current Command Prompt session, run the following commands, replacing the value of:

- `DBSQLCLI_HOST_NAME` with your warehouse's **Server hostname** value from the requirements.
- `DBSQLCLI_HTTP_PATH` with your warehouse's **HTTP path** value from the requirements.
- `DBSQLCLI_ACCESS_TOKEN` with your personal access token value from the requirements.:

```bash
set DBSQLCLI_HOST_NAME="adb-12345678901234567.8.azuredatabricks.net"
set DBSQLCLI_HTTP_PATH="/sql/1.0/warehouses/1abc2d3456e7f890a"
set DBSQLCLI_ACCESS_TOKEN="dapi12345678901234567890123456789012"
```

To set the environment variables for all Command Prompt sessions, run the following commands and then restart your Command Prompt, replacing the value of:

- `DBSQLCLI_HOST_NAME` with your warehouse's **Server hostname** value from the requirements.
- `DBSQLCLI_HTTP_PATH` with your warehouse's **HTTP path** value from the requirements.
- `DBSQLCLI_ACCESS_TOKEN` with your personal access token value from the requirements.

```bash
setx DBSQLCLI_HOST_NAME "adb-12345678901234567.8.azuredatabricks.net"
setx DBSQLCLI_HTTP_PATH "/sql/1.0/warehouses/1abc2d3456e7f890a"
setx DBSQLCLI_ACCESS_TOKEN "dapi12345678901234567890123456789012"
```

### Command options

To use the `--hostname`, `--http-path`, and `--access-token` options to provide the Databricks SQL CLI with authentication details for your Databricks SQL warehouse, do the following:

Do the following every time you run a command with the Databricks SQL CLI:

- Specify the `--hostname` option and your warehouse's **Server hostname** value from the requirements.
- Specify the `--http-path` option and your warehouse's **HTTP path** value from the requirements.
- Specify the `--access-token` option and your personal access token value from the requirements.

For example:

```bash
dbsqlcli -e "SELECT * FROM default.diamonds LIMIT 2" \
--hostname "adb-12345678901234567.8.azuredatabricks.net" \
--http-path "/sql/1.0/warehouses/1abc2d3456e7f890a" \
--access-token "dapi12345678901234567890123456789012"
```
